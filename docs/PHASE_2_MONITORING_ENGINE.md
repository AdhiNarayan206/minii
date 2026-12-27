# Phase 2 — Monitoring Engine

**Weeks:** 3–4  
**Purpose:** build the Python “doctor” that compares a validated incoming batch with the trusted reference and produces structured, explainable results. No API, database or UI in this phase.

**Read first:** `CONTRACTS.md` Sections 3–5. Keep Phase 1 artifacts available.

## Phase outcomes

1. `monitoring/contracts.py`: typed, JSON-serialisable result objects.
2. Data-quality checks for missing values, duplicates, ranges, columns and types, plus unseen categories and label validity.
3. Numeric KS, categorical chi-square, numeric/categorical PSI with reference-fitted bins/categories and effect sizes.
4. Prediction drift for classification (probability and class) and regression (predicted value).
5. Performance monitoring for both tasks, only with complete valid true labels.
6. Candidate alert ranking and plain-language reasons driven by one config object.
7. `MonitoringEngine.run(...)` that orchestrates everything and never crashes on soft data problems.
8. Passing unit tests on synthetic data plus tests against real Phase 1 artifacts.
9. A CLI or script that runs the engine on a sample batch so results can be inspected without a web app.

## Slices

| Slice | Output | Key tests |
|---|---|---|
| 1. Contracts and config | `contracts.py`, `config.py`, default config JSON | serialisation, defaults valid |
| 2. Frame validation and quality | `quality.py` | each check passes/fails on synthetic frames |
| 3. PSI utility | `drift/psi.py` | identical PSI = 0; unseen/rare categories; frozen bins |
| 4. KS and chi-square | `drift/ks.py`, `drift/chi_square.py`, `drift/combine.py` | no shift vs clear shift; effect sizes |
| 5. Prediction drift | `prediction.py` | probabilities, classes, regression values |
| 6. Performance | `performance.py` | labels present/absent/partial/invalid; edge metrics |
| 7. Ranking and reasons | `ranking.py`, `reasons.py` | unimportant drift down-ranked; critical schema alert |
| 8. Engine orchestration | `engine.py`, demo script | end-to-end synthetic and real-artifact runs |
| 9. Ingestion-readiness tests | tests for missing columns, extra columns, bad types | partial results, no crashes |

## Slice 1 — Contracts and config

- Use Pydantic v2 models (installed/pinned in this phase) for `QualityCheck`, `QualitySummary`, `DriftTestResult`, `DriftFeatureResult`, `DriftSummary`, `PredictionTestResult`, `PredictionDriftResult`, `PerformanceMetricResult`, `PerformanceResult`, `AlertCandidate`, `OverallResult`, `MonitoringResult`, and `RunConfig`.
- Enums or literal unions for severity, alert type, task type and test names. Validate that scores are finite and in `[0, 1]`.
- Put candidate defaults from `CONTRACTS.md` Section 5 in a JSON config file under `monitoring/configs/candidate_v1.json` plus typed loader/model. No threshold numbers buried in functions.
- The engine should be callable with a plain dict for schema/reference/importance and a fitted scikit-learn model. Do not import `joblib.load` inside core monitoring functions; the caller (demo script, later the backend) loads trusted artifacts.

**Check:** every model can be created, serialised with `model_dump(mode="json")` and parsed back; invalid severity or score fails validation.

## Slice 2 — Frame validation and quality

Treat the incoming frame as untrusted text: every cell is either a string or already missing (from CSV parsing). Do not assume pandas already inferred the right dtypes.

Suggested flow:

1. Preserve the row count. Strip surrounding whitespace on headers and string values.
2. Normalise missing tokens: empty/whitespace-only cells and, for Adult, the exact token `?`; treat them as missing. Do not treat `"0"` or `"None"` as missing.
3. Column checks: required features missing/present, unexpected columns (everything except features and optional `target`).
4. Coerce numeric features with a strict finite-number parser. Decide how `"nan"`, `"inf"`, `"1e309"` are treated (reject as invalid, not silently accepted). Invalid tokens become missing for modelling and are counted separately.
5. Categorical features stay strings. Compare against `schema.allowed_values` after stripping whitespace to count unseen categories. Do not lowercase/case-fold silently.
6. Per-feature checks: missing rate, invalid-type rate (numeric only), out-of-range rate (numeric only, over parsed values), unseen-category rate (categorical only).
7. Batch checks: exact duplicate rows within incoming batch; target presence/validity/completeness.
8. Assign severities from config cut-offs. `passed` is true when severity is `none`. Every check produces a clear message with real numbers.

Important nuances:

- For Adult, `?` is already converted to a real missing value in the reference split. Incoming `?` should count as missing, not invalid type, for categorical features.
- If a required column is absent, do not invent an all-missing column silently. Record `missing_column` critical, exclude that feature from drift, and mark predictions unavailable.
- Out-of-range values are quality findings; do not clip them for drift or prediction in v1. Leave them as parsed. Document this.
- Duplicate rate uses `frame.duplicated(keep="first")` semantics on raw incoming values; report count and rate and compare against the duplicate-rate cut-offs in config (the reference split is de-duplicated, so its duplicate rate is zero). Keep it simple and tested.
- Target: for classification, accept only the two known labels after stripping whitespace and normalising a single trailing dot (mirroring Phase 1); reject other tokens. For regression, target must parse as a finite number. `labels_available` is true only if the target column exists and every row has a valid label.
  - `target` column absent: informational `labels` check, `passed=true`, severity `none`; no alert; performance `null`.
  - `target` present but any label blank/invalid: failed `labels` check with severity `low` (candidate default); it can produce a `data_quality` alert with the mapped severity score; performance `null`.
  - `target` present and all labels valid: `labels` check passes; performance is computed if predictions are available.
- The output must contain a cleaned/coerced copy of the frame for drift/prediction. Keep this return value internal; the public quality result holds only checks and summary.

**Tests (`monitoring/tests/test_quality.py`)** using tiny synthetic schema/frame fixtures:

- Clean frame → all checks pass, no alerts from quality.
- 20% blanks in a numeric column → missing check with correct value and severity; invalid-type count unaffected.
- `"abc"` and `"inf"` in a numeric column → invalid-type count/rate, measured over non-blank cells; missing rate stays 0; both kinds of unusable cells are excluded from drift and treated as `NaN` for prediction.
- Out-of-bounds value → correct out-of-range rate; boundary values pass (inclusive/exclusive tests for both lower and upper bounds).
- Duplicate rows → exact count and rate.
- Unseen category → counted; unseen category that is only whitespace is missing instead.
- Missing required column → critical check, prediction drift null in engine tests, feature skipped from drift.
- Extra column → flagged and ignored for modelling; `target` is allowed and never treated as a feature.
- Absent target → `labels_available=false`, informational passing `labels` check and no labels alert; partial/invalid target present → failed `labels` check and alert, still `labels_available=false`; complete valid targets → `labels_available=true` and passing check.

Test thresholds with custom config values, not only defaults, so the tests do not break when Phase 3 tunes defaults.

## Slice 3 — PSI (`monitoring/drift/psi.py`)

Implement a reusable `population_stability_index(reference_values, incoming_values, kind, ...)` or separate numeric/categorical helpers with a shared proportion/PSI calculation.

Reference-fitted grouping:

- Numeric: compute quantile bin edges on non-missing reference values with at most 10 quantile bins (deciles). Remove duplicate edges; always use `-inf` and `+inf` as outer edges. Incoming values are binned with these edges. Identical all-equal reference values produce one bin covering everything.
- Categorical: keep reference categories whose reference share is at least `min_category_share` (candidate 1%; count-based equivalent is fine if documented). Map other reference categories and every unseen incoming category to `__OTHER__`.

Proportion and PSI rules:

- Work with the same ordered bin/category set for reference and incoming.
- Zero handling: add `psi_epsilon` (candidate `1e-6`) to any zero proportion, then renormalise each distribution to sum to 1. Write the formula in the docstring and in the report.
- `PSI = sum((p_ref - p_in) * ln(p_ref / p_in))`; clamp tiny negative values caused by floating point to 0.
- Return the raw PSI, normalised effect `min(1, psi / psi_saturation)`, and details (`bin_edges` or category map, proportions, epsilon).
- If incoming has no usable non-missing values, return unavailable with reason, `drifted=false`; quality checks already capture missingness.

**Tests (`test_psi.py`)**:

- Identical distributions → PSI approx 0 (allow `< 1e-12`).
- Known distribution shift → PSI positive and larger than identical; hand-check one small example on paper if possible.
- Numeric bins derived from reference: passing a different incoming distribution does not change `bin_edges`.
- Duplicate quantile edges (constant or skewed reference) handled; no zero-width bins.
- Unseen category produces positive PSI and appears in `__OTHER__`.
- Rare reference categories merged; normalised effect saturates at 1 for large PSI; raw PSI remains > saturation.
- Missing values are excluded from distribution tests.

## Slice 4 — KS, chi-square and feature combination

### Numeric KS (`drift/ks.py`)

- Drop missing values from reference and incoming separately.
- Require at least `min_numeric_sample` (candidate 20) non-missing values on each side; otherwise unavailable (`drifted=false`, clear `details.reason`, no fake p-value).
- Use `scipy.stats.ks_2samp(reference, incoming)` and store statistic and p-value. `effect_size = statistic`, `normalized_effect = statistic`.
- If reference is constant and incoming identical, KS statistic 0 and p=1 should not flag drift. Let the test function decide; add a test.
- Flag test when `(p_value < alpha and effect_size >= min_effect)`.

### Categorical chi-square (`drift/chi_square.py`)

- Drop missing values.
- Use the same reference-fitted category grouping as categorical PSI (kept reference categories + `__OTHER__`).
- Build a 2×k count table. If incoming has no non-missing values or fewer than 2 categories in total, mark unavailable with reason.
- Run chi-square test of homogeneity without Yates correction. `effect_size = sqrt(chi2 / n)` (Cramér’s V for 2×k). p-value from the chi-square distribution with appropriate degrees of freedom.
- If any expected cell count is below 5, set `details.low_expected_counts = true` (and list cells); still report the statistic/p-value, and mention the limitation in docs. Do not silently merge arbitrarily to hide it.
- Flag using the same rule as KS with the Cramér’s V effect size.

### Combining

For each present feature, run both the appropriate statistical test and PSI, sharing the reference grouping logic. Produce `DriftFeatureResult` with both tests, `drifted = any(test.drifted)`, `drift_strength = max(normalized_effect)`.

Flag rule per test (candidate defaults in config):

```text
flag = (p_value < alpha and effect_size >= min_effect) or (psi >= psi_threshold)
```

PSI test has no p-value; its flag depends only on PSI. KS/chi-square tests do not use the PSI rule directly. This keeps the evidence for each flag clear.

**Tests (`test_ks.py`, `test_chi_square.py`, `test_combine.py`)**:

- Same distribution samples (fixed seed) → not flagged with effect-size gate; clear shift → flagged with effect size above threshold.
- Large samples with a tiny shift can have small p-value but effect below `min_effect` → not flagged. Create such a case and comment on it.
- `alpha`/`min_effect` changes are respected.
- Too-few values → unavailable result, not an exception.
- Chi-square effect size matches an independent direct calculation for a small count table; low-expected-count warning set when appropriate.
- Feature result contains both tests; strength equals max normalised effect; one flagged test sets `drifted=true`.

## Slice 5 — Prediction drift (`prediction.py`)

Inputs: cleaned feature frame, fitted pipeline, task/schema, reference, config. Output: `None` if predictions cannot be produced (missing required feature columns); otherwise a `PredictionDriftResult`.

- Only run when every required feature column is present. Values still missing/invalid after coercion can go through the pipeline’s imputer, so predictions are still computed for bad values (quality alerts cover the problem).
- Compute predictions once; catch genuine model errors and return `prediction_drift=None` with a clear quality/error reason rather than crashing the batch? Decide: programming errors should surface in tests; known unavailability is structural (missing columns). For production API, an unexpected model error is a 500, not a silent null. Keep null for missing columns and label it as unavailability.
- Classification:
  - Find the positive-class index from the pipeline’s final estimator `classes_`. Do not assume class index 1 without checking; verify with a test.
  - Probability = `predict_proba(X)[:, positive_index]`; predicted label = `predict(X)`.
  - Tests: probability KS, probability PSI, class chi-square, class PSI. Use the same drift functions/config; references for prediction tests are the reference split’s predictions computed with the same loaded model.
  - Summary: mean, std, min, max probability; positive rate = share predicted positive. Optionally quantiles.
- Regression: predicted value KS and PSI; summary mean/std/min/max/quantiles.
- `prediction_change = max(normalized_effect)`; if a test is unavailable (for example too few samples), exclude it from max with 0 fallback and record the reason.
- Reference predictions must be cached with the artifact/run or computed once per engine call, not recomputed from the incoming file.

**Tests (`test_prediction.py`)** on synthetic scikit-learn pipelines:

- Binary classifier probabilities cover both classes; positive class index is correct even if training data order is reversed.
- Clear input shift changes prediction change; identical data gives near-zero change.
- Regression predictions shift under input shift; `prediction_change` is bounded.
- `prediction_drift is None` for missing feature column (engine-level test).
- No target column is ever passed to `predict`.

## Slice 6 — Performance (`performance.py`)

Preconditions: target column present, every row has a valid label (validated in quality slice), predictions available. If any precondition fails → `None`; do not partially score.

- Classification: compute accuracy, precision, recall, F1, ROC-AUC using positive label `>50K` and incoming predicted probabilities. If ROC-AUC is undefined because only one true class exists, keep `value=null, delta=null, degraded=false` with a note. Other metrics still compute.
- Regression: MAE, RMSE, R². R² can be negative for a bad model; that is valid. If fewer than 2 rows, do not compute R²/RMSE meaningfully; return `None` or note it — pick one and test it. Recommended: require at least 2 labeled rows, otherwise performance is unavailable with a reason.
- For each metric, compare to the baseline value from `baseline_metrics.json` passed in by the caller (the engine must not read files). `delta = value - baseline_value`.
- Apply degradation rules from config: absolute margins for higher-is-better metrics, relative increase for MAE/RMSE. Missing baseline metric or undefined value → not degraded, with note.
- `labels_available` in the overall run record comes from the caller/quality result; performance being non-null must agree with it.

**Tests (`test_performance.py`)**:

- Perfect predictions on tiny data match expected values; worse predictions trigger `degraded` for the right direction (drop for F1, increase for RMSE).
- No target → `None`; target with one blank cell → `None`; invalid label token → `None`.
- Single-class true labels → ROC-AUC null with note, accuracy/F1 still present.
- Degradation margins are read from config; boundary exactly equal to margin is not degraded (decide strict vs inclusive and test it).
- Baseline metrics are used as given; the engine does not read JSON files.

## Slice 7 — Ranking and reasons (`ranking.py`, `reasons.py`)

Implement the contract rules exactly; these are candidate defaults until Phase 3 tunes them.

- Feature score `S_f` using `drift_strength`, feature quality score, `prediction_change` and normalised importance from the mapping. Clip the result to `[0, 1]`.
- Importance lookup: every feature in schema must exist in importance mapping; missing mapping is a configuration error (raise clear error in tests), not silently zero. Zero importance is valid and uses the importance floor.
- Severity mapping from score bands (`low` below medium band, etc.). Make the band function handle alert threshold and bands consistently; test boundaries.
- Generate feature risks, batch quality alerts, prediction drift alert, performance degradation alerts exactly as in `CONTRACTS.md` Section 4. Watch the duplicate-alert rule for missing columns.
- Sort all alerts by score descending with the documented tie-break; assign `rank` 1..n. Overall score/severity computed from the sorted alerts.
- Reasons: small template functions using actual feature names, test names, effect sizes, p-values, importance rank, missing rates and metric values. Keep two decimal places for large numbers and scientific notation where helpful; make messages deterministic so tests can assert substrings. Examples:
  - “Strong drift in capital-gain (KS = 0.31, PSI = 0.42); it is ranked #1 by validation importance.”
  - “8.0% of age values are missing, above the 5.0% medium threshold.”
  - “Required column native-country is missing, so predictions could not be produced.”
  - “F1 fell from 0.80 to 0.71 (drop 0.09), beyond the 0.03 degradation margin.”
- No vague reasons like “anomaly detected”. No LLM.

**Tests (`test_ranking.py`, `test_reasons.py`)**:

- Hand-calculated score for a synthetic case matches to floating tolerance.
- Same drift on a high-importance feature produces a higher score than on a zero-importance feature; with `importance_floor` a huge quality problem on a low-importance feature can still alert.
- Purely unimportant mild drift with no quality/prediction problem stays below threshold (this is the key stress-test behaviour, tested at engine level too).
- Critical missing column yields a critical `data_quality` alert score 1.0 and suppresses feature risk for that feature.
- Prediction drift flagged creates prediction alert; measured degradation creates performance alert with expected score.
- Ties sort deterministically; rank numbers are consecutive; overall max matches top alert.
- Reason strings contain real numbers and no placeholder tokens.

## Slice 8 — Engine orchestration and local demo

`MonitoringEngine` (or a top-level `run_monitoring(...)` function) takes the inputs from `CONTRACTS.md` and performs:

1. Validate/coerce frame and run quality checks; determine `labels_available`.
2. Feature drift for each present feature.
3. Prediction drift if all required features are present.
4. Performance if labels valid and predictions available.
5. Ranking/reasons and overall result.
6. Return a `MonitoringResult`.

Return the parsed/coerced features needed by prediction, but do not mutate the caller’s DataFrame. Use only deterministic operations.

Create a small runnable demo, for example `python -m monitoring.demo`, that loads the trusted adult and housing artifacts from `data/artifacts`, samples a batch from the **reference** or **test** split with a fixed seed, runs the engine and prints a compact summary plus writes `data/demo/result.json` (gitignored). Do this for both datasets. Also run hand-made bad batches:

- one with missing numbers/categories and duplicates;
- one missing a required column;
- one with training labels included and one without labels.

Inspect the JSON yourself. The unlabeled batch must show `performance: null`; the labeled batch must show real metrics. Compare a same-distribution batch with a deliberately shifted batch (for example, take Adult rows with `capital-gain > 5000` and run the engine) to confirm drift rises.

**Engine integration tests (`test_engine.py`)**:

- Clean labeled and unlabeled batches: structure matches contract; no alerts on same-distribution small batch unless a legitimate quality threshold fires (choose fixture/config to make it deterministic); performance null when unlabeled.
- Batch with required column removed: no crash, critical alert, `prediction_drift` null, `performance` null, other features still tested.
- Batch with heavy missingness in an unimportant feature, normal elsewhere: quality alert appears even if permutation importance is zero.
- Misleading drift case: inject obvious drift only in the lowest-importance feature, keep predictions/performance stable by using a model that ignores it (or synthetic data); feature alert is low/absent and lower than an equivalent drift on the top feature. This is a unit-level preview of the Phase 3 stress test.
- Result is JSON-serialisable and deterministic across repeated runs with the same inputs.

## Phase 2 gate checklist

- [ ] All quality checks from `CONTRACTS.md` implemented and unit-tested.
- [ ] KS, chi-square and PSI use reference-fitted bins/categories; effect sizes stored.
- [ ] PSI identical-distribution test passes with tight tolerance; zero-handling documented.
- [ ] Prediction drift works for both models and returns `null` when prediction is impossible.
- [ ] Performance appears only with complete valid labels; never estimated.
- [ ] Candidate ranking formula implemented from config; reasons use real evidence.
- [ ] Engine handles missing columns, bad types, missing labels and unseen categories without crashing.
- [ ] Demo commands for both models produce real JSON inspected by you.
- [ ] All `monitoring/tests` pass; real pytest output saved in the progress log.
- [ ] `docs/phase2_engine_notes.md` explains formulas, PSI binning/zero handling and any deviations.

## Viva questions for the Phase 2 review

Prepare all six; three will be asked.

1. With 5,000 reference rows and 500 incoming rows, a 0.01 shift in mean age gives `p < 0.001`. Why should that not automatically create a high-priority alert, and what does your PSI or KS effect size add?
2. Why are PSI bin edges computed from the reference split rather than recomputed on each incoming batch? What bug would recomputing cause?
3. A categorical incoming batch contains a category never seen in the reference. Trace exactly what your chi-square and PSI implementations do with it, including expected counts and zero handling.
4. Your engine returns `performance: null` for a batch with labels for only 80% of rows. Is that the right choice? What alternative would be honest, and what problem would scoring only the labeled rows create?
5. Show the score calculation for a feature with strong drift, zero permutation importance and no quality problems. What does `importance_floor` do, and why keep a floor at all?
6. Which failure mode is more dangerous in this phase: crashing on a malformed batch, or quietly returning zero drift when a check could not run? How does your result format make “not computed” visible?

## Reporting back

Use the same report template as Phase 1, with Phase 2’s commands/output. Stop after sending it and wait for review.
