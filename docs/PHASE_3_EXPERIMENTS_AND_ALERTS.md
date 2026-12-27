# Phase 3 — Experiments and Alerts

**Weeks:** 5–6  
**Purpose:** test whether ModelGuard’s alert ranking actually helps, with honest, reproducible experiments. This phase produces your main contribution and your most important resume evidence.

**Read first:** `CONTRACTS.md` Sections 4, 5 and 8, and the completed Phase 2 engine notes.

## The question you are testing

> If alerts are ranked using drift size, feature importance, data-quality problems and prediction change, does the system separate **actionable problems** from harmless changes better than (a) alerting on any drift and (b) ranking by drift size alone?

An **actionable batch** is one where an injected change should make a responsible engineer investigate: important-feature drift, missing-value damage, a meaningful prediction shift, concept drift with labels available, etc.

**Harmless change (nuisance):** an unimportant feature drifts, but the model barely uses that feature, predictions stay stable and measured performance stays within its normal range. This is a negative for actionable evaluation. Raw “did any drift test fire?” is reported separately — do not hide it.

The result may show that ModelGuard is not better. Report that honestly with evidence.

## Phase outcomes

1. `experiments/scenarios.py`: deterministic generators for all seven scenarios.
2. `experiments/evaluate.py`: batch-level precision/recall/FPR, detection delay, per-scenario rates, optional top-alert hit rate.
3. Threshold/weight tuning code that **can only see validation trials**.
4. A frozen config file, saved before any test trials.
5. Final test results for any-drift, drift-size-only, ModelGuard and Evidently, label-free and label-aware views.
6. `experiments/results/`: trial-level CSV (small), summary CSV/JSON (including a single `summary.json` for the API/dashboard), configs, seeds and figures.
7. `docs/phase3_experiment_report.md`: methods, real tables, failures, limitations, threats to validity.
8. Tests for scenario invariants, metric calculations, delay logic, tuning boundaries and determinism.

## Fixed experimental setup

- Batches are drawn **with replacement** from the source split for the current phase (validation for tuning; test for final), using a dedicated NumPy generator for each trial.
- Each trial has **10 batches** of **500 rows**. Use the same batch size and source-split size for both datasets and all strategies.
- Onset for abrupt scenarios: **batch 4** (1-based). Batches 1–3 are normal; batches 4–10 carry the injected condition.
- Gradual drift: batches 1–3 normal; batches 4–10 use non-zero mixing weights increasing to full strength, for example `[0.10, 0.25, 0.40, 0.55, 0.70, 0.85, 1.00]`. Onset is still batch 4; document the exact weights.
- Tuning trials: **10 disjoint seeds**, source split = validation. Final trials: **30 different seeds**, source split = test. Never use a tuning seed in final evaluation. Write the seed lists into the config/results.
- Batch size, seeds and scenario definitions are fixed **before** tuning starts. If you must change something after seeing validation results, record why; never change it after seeing test results.
- Every random operation (sampling, selecting rows, injecting missingness, choosing labels to flip) uses a seed derived from the trial seed and batch index so a trial can be regenerated independently. Passing the same seed twice must produce identical batches.

Sampling with replacement can create duplicates inside a batch, which would trigger duplicate-quality checks. Decide deliberately: either sample without replacement within each batch from the source pool (then batches across a trial may overlap but within-batch duplicates are avoided) or sample with replacement and treat within-batch duplicates as part of the scenario. Recommended: sample **without replacement within each batch** from the source split (500 of thousands), with a fresh generator per batch; batches within a trial use different draws from the same pool. Document this.

## What each scenario injects

Use the **validation split only** to choose which feature counts as “important” or “unimportant” — specifically the validation permutation importance saved in Phase 1, not test importance. For each dataset, pick:

- `top_feature`: highest-importance **numeric** feature. (Numeric makes the gradual mixing and shift easy to implement.)
- `bottom_feature`: lowest-importance feature with non-degenerate variation. If the absolute lowest is constant, pick the next lowest and document why.

Do not hardcode feature names before checking your real importance file; record the chosen names in `scenario_metadata.json`. If the top feature is categorical for some reason, either handle categorical weighted resampling cleanly or choose the highest-ranked numeric feature and say so.

### 1. `normal`

All 10 batches are plain draws from the source split. No injection. Every batch is a negative.

### 2. `sudden_drift`

For batches 4–10, draw rows from the source split with probabilities weighted toward the upper tail of `top_feature`, so its distribution shifts clearly upward (for example weights proportional to `1 + 3 * I[value ≥ training 75th percentile]`, or a stronger well-documented scheme). Keep each row’s original features and target together. All 10 batches are labeled by you at evaluation time: 1–3 negative, 4–10 positive/actionable.

This is covariate shift: input distribution changes, the true relationship between features and label is unchanged for each row. If sampling becomes impossible because the tail is too small, use a smoother weighting, not a crash.

Before running final trials, verify on validation that the injected batches show nonzero drift and the top feature is actually flagged at a reasonable rate under candidate thresholds. Do not tune on test.

### 3. `gradual_drift`

For batch 4 onward, build the batch as a mixture: sample the batch from the tail-weighted “drifted” distribution and from the normal source distribution, keeping a fraction `alpha_t` from the drifted pool and `1 - alpha_t` from the normal pool, with `alpha_t` from the weights above. Each row is sampled without replacement within its pool. Onset is batch 4; delay counts from batch 4. Every injected batch (4–10) is positive, even at small `alpha` — that is the point of measuring delay.

### 4. `missing_values`

For batches 4–10, after drawing normal rows, set a fixed fraction of cells in 2–3 features to missing. Recommended: 25% of values in `top_feature` plus 25% in one other numeric feature and 25% in one categorical feature (or 30% in `top_feature` only — pick one and record it). Preserve labels. Batches 4–10 are positive/actionable; quality monitoring should be the primary signal.

Before freezing, verify on validation that this produces a quality alert under candidate thresholds. Do not inject so much missingness that the model pipeline cannot predict; if it still predicts via imputation, performance may stay stable, and that is fine — the missingness itself is the actionable problem.

### 5. `prediction_shift`

Goal: shift the distribution of the model’s outputs without changing the feature→label relationship. For batches 4–10, draw rows from the source split with weights based on the model’s predicted score computed on the source split:

- classification: weight toward rows with high predicted positive probability (for example lines in the top 20% get weight 4, others weight 1);
- regression: weight toward rows with high predicted value (for example top 20% get weight 4).

Each row keeps its true label. This is selective sampling, so feature drift may also occur; that is allowed. Record the observed incoming positive rate/mean prediction in results so the shift is visible. Batches 4–10 are positive/actionable. Verify on validation that prediction drift and/or drift detection responds at a reasonable rate before freezing.

### 6. `concept_drift`

Goal: change the relationship between features and labels while keeping the **feature distribution** normal. For batches 4–10, draw normal rows from the source split and alter only the target:

- Adult (classification): flip labels for a random fraction of rows (for example 30%, or choose a deterministic rule like flipping positive labels more often). Features stay unchanged.
- Housing (regression): change labels systematically, for example add +1.0 to targets for a random 30–50% of rows, or add a fixed shift to all targets. Keep values finite. Features stay unchanged.

This scenario has two views:

- **Label-free view:** the engine does not receive `target` (or performance is disabled). Feature drift is zero by construction; predictions are unchanged because features are unchanged; no strategy can reliably detect it. Report these missed detections as a real limitation, not a bug to hide.
- **Label-aware view:** the engine receives the injected labels and measured performance drops. ModelGuard can alert via `performance_degradation`. The any-drift and drift-size-only baselines do not use labels and will miss it; this is part of the full system comparison and must be explained.

For concept drift, positive/actionable batches are 4–10 **only in the label-aware view**. In the label-free view, treat it as an “unobservable by design” case and discuss it; do not mix it into the primary label-free precision/recall. Practical rule: the label-free pooled table uses every scenario **except** `concept_drift` (normal, sudden, gradual, missing values, prediction shift, nuisance); concept drift gets its own table for both views. The label-aware pooled table includes all seven scenarios.

### 7. `unimportant_drift` (nuisance stress test)

For batches 4–10, shift the distribution of `bottom_feature` strongly (for example a tail-weighted sampling scheme analogous to sudden drift, possibly stronger if needed to get a clear raw drift signal). Keep labels attached to rows. Before accepting the scenario on validation, check that:

- raw feature drift on `bottom_feature` is detected often under the shared thresholds;
- model predictions and measured performance stay close to normal. Use the performance margins and/or a small pre-declared tolerance on validation (for example mean performance change within the margin and no `degraded` flag in the vast majority of validation batches).

If predictions/performance do not stay stable, try the next-lowest-importance feature or a different resampling weighting. All choices are made on validation and recorded before final test. If **no** feature allows stable-performance drift, report that honestly and treat the scenario results with that caveat.

All 10 batches in this scenario are **negatives for actionable alerts**. Separately compute the raw feature-drift flag rate on batches 4–10 (the “any drift fires” rate) to show what a naive strategy would do.

### Scenario summary

| Scenario | Batches 4–10 | Actionable positive? | Main signal |
|---|---|---|---|
| `normal` | normal | No (all 10 negative) | none |
| `sudden_drift` | tail-weighted top feature | Yes | drift + importance + prediction |
| `gradual_drift` | linearly growing mixture | Yes (all injected batches) | drift + importance + delay |
| `missing_values` | injected missing cells | Yes | quality (+ drift if missingness affects it) |
| `prediction_shift` | score-weighted sampling | Yes | prediction change (+ drift) |
| `concept_drift` | same features, altered labels | Yes when labels present; not observable without labels | measured performance |
| `unimportant_drift` | tail-weighted bottom feature | No (all 10 negative) | should be de-prioritised |

## Batch truth and the two views

For each dataset and each trial of a scenario, construct a truth table for batches 1–10 as above. For metrics:

- **Positive batch:** an injected/actionable batch.
- **Negative batch:** normal batches, and all batches of `unimportant_drift`.
- A strategy’s decision for a batch is binary: did it produce at least one alert?

Two evaluation views:

1. **Label-free view (primary for the ranking claim):** pass batches to every method without the target column. All four methods receive the same inputs (features). ModelGuard still uses drift, importance, quality and prediction change. Concept drift is shown separately as missed-by-design. Evidently is compared here as a feature-drift benchmark.
2. **Label-aware view (full system):** pass true labels too. ModelGuard additionally creates measured-performance alerts; any-drift and drift-size-only remain feature-drift-only methods (state this asymmetry plainly; it reflects how each strategy is defined). Evidently remains the feature-drift benchmark and is not credited with label-aware alerts.

Do not tune ModelGuard’s weights separately for the two views. One frozen config. Performance margins may be tuned on validation in the label-aware view only.

## Four strategies

### Shared drift-test calibration (used by A, B and C)

Before tuning the ranking methods, select **one** shared set of engine drift-test cut-offs `(alpha, min_effect, psi_threshold)` from a small pre-declared grid on pooled validation batches (for example `alpha ∈ {0.01, 0.05, 0.10}`, `min_effect ∈ {0.05, 0.10, 0.15}`, `psi_threshold ∈ {0.10, 0.25}`). Each triple is scored by the batch F1 of the binary “any feature drift flag” decision on validation batches (label-free, excluding concept drift); tie-break by lower FPR, then higher recall, then first triple in the documented grid order. These cut-offs are frozen and used by the engine for all three strategies. This makes “drift” mean the same thing for every strategy; the comparison is then about what each strategy does with those signals, not about different definitions of drift. Record this design choice and its limitation in the report.

### A. Any drift

- Uses only the shared feature-drift flags: alert if `any(feature.drifted for feature in drift.features)` under the frozen shared cut-offs. No separate decision threshold.
- No importance, quality, prediction or performance signals. This is the naive baseline at the shared calibration.

### B. Drift size only

- Score for a batch = `max(feature.drift_strength over features)` in `[0, 1]`, computed under the same frozen drift cut-offs.
- Alert if score ≥ a threshold tuned on validation for B alone (candidate grid e.g. 0.00 to 1.00 step 0.05; choose by the shared selection rule).
- No importance, quality, prediction or performance signals.

### C. ModelGuard

- Full engine result per batch under the same frozen drift cut-offs. Decision = at least one alert in the result.
- Tune on validation: weights `(w_d, w_q, w_p)` over a small documented grid summing to 1, `importance_floor` (candidate values 0.1/0.25/0.4), and the alert threshold. Keep the grid small enough to finish and avoid overfitting: for example weights in steps of 0.1 with each weight ≥ 0.1 and sum to 1 (36 combos), 3 floors, about 10 alert thresholds. Do not rerun the full engine for every weight combination: precompute per-feature signals (`drift_strength`, `quality_score`, `prediction_change`, `importance`) once for validation batches, then score cheaply. Remember that a batch alert is `any alert` across feature risks, prediction alerts, batch quality alerts, etc.; feature-risk scores can be recomputed inside the loop, but fixed prediction/quality/performance alerts stay the same.
- Select by best validation F1 (tie-break lower FPR, higher recall, then pre-declared deterministic grid order, e.g. sort keys ascending and take the first).
- For the label-aware view, also tune performance margins on validation using label-aware batches. Weights and the feature alert threshold stay as tuned for label-free scoring (do not re-tune them on label-aware test or silently optimise twice).

### D. Evidently (benchmark, data drift only)

- Install and pin a version compatible with Python 3.13 in this phase. Use the modern Report/API for your installed version; do not copy outdated blog snippets blindly. Read `python -m pip show evidently` and the installed docs.
- Build a thin adapter (`evidently_adapter.py`) that takes `reference_df` and `current_df` with only feature columns and returns a per-batch drift score: share/proportion of features flagged as drifted, plus per-column values if extractable. Use a drift preset appropriate for mixed numeric/categorical data (for example `DataDriftPreset` or the current equivalent with KS for numeric and chi-square for categorical). Inspect one report result first and write a contract test around your extraction.
- Tune the score threshold on the same validation batches (grid e.g. 0.05 to 0.95 in steps of 0.05; choose best F1 by the shared rule). Freeze it.
- Scope: Evidently is a benchmark for **feature drift detection**, not for the combined ranking contribution. In the results tables put it under “data-drift detector benchmark” so readers do not think it received importance/quality/performance signals.
- If Evidently cannot be installed or run on this machine, stop and consult the mentor. Do not silently remove the benchmark or fabricate its numbers.

## Tuning procedure (validation only)

1. Generate validation trials for all scenarios (10 seeds). Store per-batch records: dataset, scenario, trial seed, batch index, truth, per-feature signals, prediction change, quality checks, drift flags, performance metric deltas, Evidently share.
2. Tune **one shared config across both datasets** by pooled validation F1 on batches (don't tune separate configs per dataset; add that as future work if useful). This keeps the API simple: both models use the same frozen monitoring config. State this in the report.
3. Run the shared drift-test calibration first, then tune B's threshold, C's weights/floor/threshold and Evidently's share threshold as described. Recompute only the cheap decision functions for grid search. Tune label-aware performance margins separately on validation as described under C.
4. Save the winning configs to `experiments/configs/frozen_config.json`: engine/drift/quality/ranking/performance settings, comparator thresholds, Evidently version/threshold, scenario metadata (top/bottom features, weights, rates), seed lists, grid definitions, code version/commit if using Git. Record a SHA-256 hash of the frozen config before touching test.
5. Only then run the final test trials (30 seeds) with the frozen config. Do not edit weights/thresholds afterward. If a genuine bug forces a rerun, document the bug and rerun validation tuning as needed before re-running test once.

## Metrics

### Batch-level detection

From all batch decisions across final trials, per dataset and pooled (if using shared config), for each observable scenario and for pooled positive/negative batches:

- `TP`, `FP`, `FN`, `TN`.
- **Precision** = TP / (TP + FP); **Recall** = TP / (TP + FN); **FPR** = FP / (FP + TN). Define behaviour when denominator is zero as `null` with note, not 0.
- Also compute **normal FPR** on `normal` batches and **nuisance false-alert rate** on `unimportant_drift` batches separately; these are the most interpretable failure numbers.
- Report per-trial values as mean ± std across the 30 seeds and pooled counts. State which is which.

### Detection delay

For each scenario with an onset and each final trial:

- Look at alerts at batch index ≥ onset. The first such alert index minus onset gives delay in batches (0 = alerted on first injected batch, 1 = next batch, …).
- If there is no alert from onset through batch 10 → `undetected`. Count it as undetected. Do not drop it, do not set it to 10, do not average it as 0.
- If a trial alerts only **before** onset and never on/after onset, it counts as a false positive before onset and `undetected` for delay (be explicit; do not count pre-onset alerts as detection).
- Report detection rate (detected trials / total trials), median delay and IQR (or mean ± std) **among detected trials**, and number undetected. For `gradual_drift`, the same rule applies from batch 4.
- Detection delay is mainly meaningful for sudden, gradual, missing, prediction shift, nuisance (not applicable), and concept drift label-aware. For concept label-free it will be all undetected; that is a finding.

### Optional ranking quality

Because ModelGuard is about ranking, add one simple measure if time permits: for positive batches where the injected target feature is known (sudden/gradual/unimportant), check whether the **top-ranked alert** points to that feature (or whether any relevant alert is top-1/top-3). Report top-1 hit rate on positive batches and “no feature alert” rate on nuisance batches. This is secondary; do not replace the required metrics.

### Confusion-matrix edge cases

- A method that never alerts on a set of negatives gets FPR 0 but recall 0.
- A batch-level FPR computed only on negatively labelled batches; do not mix batch dimensions.
- All metrics computed by your own code must be unit-tested on tiny hand-counted examples.

## Test results to produce for both datasets

At minimum, final tables/figures should show:

1. **Main label-free table:** rows = strategies (any drift, drift size, ModelGuard, Evidently); columns = precision, recall, FPR, normal FPR, nuisance false-alert rate, plus per-scenario detection rate. Pooled over final batches, with per-trial variability noted.
2. **Detection delay table:** scenario × strategy, detection rate, median delay (IQR) among detected, undetected count.
3. **Label-aware table:** same main metrics including measured-performance alerts and concept drift, with the baseline asymmetry explained.
4. **Raw drift on nuisance batches:** share of injected nuisance batches where any feature drift flag / Evidently share fires (what the naive strategy reacts to), alongside ModelGuard’s actionable-alert rate.
5. **Selected config and top/bottom features** for each dataset.
6. **Figures** (small, readable, generated from results): per-scenario detection rate by strategy; precision vs FPR scatter; delay distribution or stacked detection counts.
7. **Failure analysis:** at least three concrete misclassifications/behaviours from the trial-level results (for example normal batches falsely alerted due to quality thresholds, slow gradual detection, concept drift missed label-free, nuisance feature not actually unimportant, Evidently false alarms). Quote trial/batch records.

`experiments/results/summary.json` is the only file the API needs for the dashboard. It must contain at least: `generated_at`, `frozen_config_hash`, `scope_notes` (short honest notes on label-free/label-aware scope), `strategies`, `datasets`, `main_label_free`, `main_label_aware`, `delay`, `scenario_metadata`, and `key_result` (one plain-language paragraph generated from the numbers or written by you and checked against them). Keep it small; tables/figures can stay in separate files.

If results show ModelGuard is worse (for example any-drift has higher recall and ModelGuard’s threshold tuning hurts recall, or importance scores are too noisy for Adult), say so and explain. Negative results are acceptable; hidden results are not.

## Project structure

```text
experiments/
├── __init__.py
├── scenarios.py          # deterministic generators + scenario metadata
├── signal_cache.py       # optional: run engine once, cache per-batch signals
├── tune.py               # validation-only grid search
├── evaluate.py           # metrics, delay, aggregation
├── evidently_adapter.py  # pinned Evidently wrapper
├── runner.py             # final test trials using frozen config; writes results
├── configs/
│   ├── grid.json
│   ├── frozen_config.json
│   └── scenario_metadata.json
├── results/
│   ├── tuning_summary.json
│   ├── frozen_config.sha256
│   ├── trials.csv
│   ├── metrics_pooled.csv
│   ├── metrics_by_trial.csv
│   ├── delay_summary.csv
│   ├── main_label_free.csv / .json
│   ├── concept_drift.csv
│   ├── summary.json                # single API-ready summary for the Experiments page
│   └── figures/*.png or .svg
└── tests/
    ├── test_scenarios.py
    ├── test_evaluate.py
    ├── test_tune_boundary.py
    └── test_results_schema.py
```

`trials.csv` with at most `datasets(2) × seeds(30) × scenarios(7) × batches(10) = 4,200` rows plus signal columns may be wide; if too large, save a slim truth/decision table and separate summaries. Keep all generated result files needed to reproduce tables, but do not commit raw datasets.

## Tests for Phase 3

`test_scenarios.py`:

- For each scenario and fixed seed, generating twice gives identical DataFrames.
- Different seeds differ (unless a scenario is inherently deterministic; choose seeds and data so they differ).
- Normal batches keep the feature/target pools; injected batches have the documented row count and no accidental target mutation except in `concept_drift`.
- In `concept_drift`, feature values are unchanged from the drawn source rows and only targets differ; in covariate-shift scenarios, labels still equal each row’s original label.
- In `unimportant_drift`, top/bottom metadata lookups work and chosen feature is numeric/varying; positive/negative truth tables match the scenario summary.
- Gradual weights apply in the right batches; check an observable proxy (for example selected proportion from drifted pool using a synthetic pool with distinguishable rows).
- Nuisance validation guard records performance stability evidence from validation only. Its test must not reference the test split.

`test_evaluate.py`:

- Confusion counts from a tiny hand-built decisions/truth list; precision, recall, FPR match hand values; zero denominators return `None`.
- Delay example: alerts at batches `[2, 5, 8]`, onset 4 → delay 1; alerts at `[1, 2, 3]` only → undetected and pre-onset FP; alerts at `[4]` → delay 0; no alerts → undetected.
- Trial aggregation mean/std and pooled counts match a small fixture; `undetected` count is reported.
- Tuning selection rule: construct validation scores where F1 ties; verify lower FPR wins; tie again → higher recall; then deterministic order.

`test_tune_boundary.py`:

- A guard/spy shows tuning reads validation trials only; no function call reaches the test split.
- Grid search chooses the known best config on synthetic signal data by the documented rule.
- Frozen config has all required keys and a stable hash across repeated writes (sort keys/format).
- Running final evaluation refuses to start if the frozen config hash does not match its recorded hash (good safety check).

`test_results_schema.py` (integration, after running):

- All strategies appear for both datasets; trial seed sets for validation and final are disjoint; final seeds count is 30.
- No `test` source appears in tuning outputs; frozen config hash matches file.
- Metric values are in valid ranges or `null`; no NaN in summary JSON; figures exist and are non-empty.

## Phase 3 gate checklist

- [ ] All seven scenarios implemented deterministically and unit-tested.
- [ ] Top/bottom features and injection parameters recorded from validation importance only.
- [ ] Evidently installed, pinned and adapted; extraction tested on a tiny synthetic input.
- [ ] Tuning used validation only, with disjoint tuning/final seeds.
- [ ] Frozen config saved and hashed before final test trials ran.
- [ ] Any-drift, drift-size-only, ModelGuard and Evidently evaluated on the same final batches.
- [ ] Label-free and label-aware results both reported; concept drift limitation explicit.
- [ ] Precision, recall, FPR, detection delay (with undetected counts) and per-scenario rates present for both datasets.
- [ ] Nuisance drift false-alert behaviour reported separately from raw drift firing.
- [ ] Failure analysis quotes real trial records; negative/weak findings included.
- [ ] `docs/phase3_experiment_report.md` complete; all results files exist.
- [ ] Phase 3 tests pass; real output pasted into the progress log.

## Viva questions for the Phase 3 review

Prepare all six; three will be asked.

1. Why is tuning on validation batches created from the validation split fair, while doing the same on the test split would not be? What exactly is the “source split” in each phase?
2. In the gradual drift scenario, a batch with mixing weight 0.10 is labelled positive. Does that unfairly punish a detector that waits for stronger evidence? Explain how detection delay and recall together tell the story.
3. Why is `unimportant_drift` treated as a negative for actionable alerts even though KS may show a real distribution change? Could an engineer reasonably disagree? Defend your ground truth.
4. Concept drift without labels is often invisible to feature-drift monitors. What exactly happens in your experiment, and why is this not fixed by lowering thresholds?
5. Suppose ModelGuard has higher precision but lower recall than any-drift. Is that “better”? Which deployment would you recommend each for, and what does your F1 tie-break rule hide?
6. Evidently is a full monitoring library, but you benchmarked only its data-drift output. Why is that the fair scope for this comparison, and what would a fair full-system Evidently comparison require?

## Reporting back

Send the Phase 1-style report plus a link/path to the experiment report, the main results table (real numbers), and one failure case. Stop and wait for review before Phase 4.
