# ModelGuard — Contracts

This file is the single source of truth for formats shared between modules. Change it deliberately, update affected tests, and tell the mentor when you do. Details marked **candidate default** are starting values to be tuned on validation in Phase 3 and frozen before test.

## 1. Data conventions

- Dataset keys: `adult_income`, `california_housing`.
- Model keys and versions: `adult_logreg` / `v1`, `housing_rf` / `v1`.
- Task types: `classification`, `regression`.
- Global split/training seed: `42`.
- Split proportions (of cleaned, de-duplicated rows): **train 60% / validation 15% / reference 10% / test 15%**.
- Processed feature files use a single target column named `target`; original target names are recorded in metadata.
- Adult target labels after cleaning: exactly `<=50K` and `>50K` (positive class is `>50K`). Remove trailing dots from the UCI test-file labels and strip surrounding whitespace.
- Housing target: `MedHouseVal` (in $100,000 units, capped near 5.00001 in the source data), stored as `target`.
- Exact duplicate rows are removed **before** splitting; record how many were removed and from which dataset.
- No preprocessing statistics are computed before splitting.

Final split files:

```text
data/splits/adult_income/{train,validation,reference,test}.csv
data/splits/california_housing/{train,validation,reference,test}.csv
```

## 2. Artifact bundle and catalog

Each trained model is stored only here, created by our pipeline:

```text
data/artifacts/{model_key}/{version}/
├── model.joblib
├── schema.json
├── feature_importance.json
├── baseline_metrics.json      # measured on the reference split
├── test_metrics.json          # measured once on the test split
├── training_metadata.json     # sources, seeds, counts, candidates, versions
└── reference.csv              # feature columns + target
data/artifacts/catalog.json    # list of trusted bundles the app may seed
```

`catalog.json`:

```json
{
  "models": [
    {"model_key": "adult_logreg", "version": "v1", "bundle_dir": "adult_logreg/v1"},
    {"model_key": "housing_rf", "version": "v1", "bundle_dir": "housing_rf/v1"}
  ]
}
```

`bundle_dir` is relative to the artifacts root and comes only from this server-side file. Never accept a path from an API client.

### `schema.json`

```json
{
  "model_key": "adult_logreg",
  "version": "v1",
  "dataset": "adult_income",
  "task_type": "classification",
  "target_column": "target",
  "positive_label": ">50K",
  "negative_label": "<=50K",
  "features": {
    "age": {
      "dtype": "numeric",
      "required": true,
      "valid_min": 17,
      "valid_max": 90,
      "observed_min": 17,
      "observed_max": 90
    },
    "workclass": {
      "dtype": "categorical",
      "required": true,
      "allowed_values": ["Private", "Self-emp-not-inc", "..."]
    }
  },
  "reference_row_count": 4800
}
```

Rules:

- `numeric`: CSV values must be finite numbers after coercion; `valid_min`/`valid_max` are inclusive domain-validity bounds from this contract, not learned target rules. `observed_min`/`observed_max` are information from the **training** split only.
- `categorical`: values are strings after stripping surrounding whitespace; `allowed_values` are reference categories. Unknown strings are “unseen categories”, not automatically invalid data.
- For regression, `positive_label` and `negative_label` are `null`.
- Adult numeric validity bounds (inclusive): `age` 17–90, `fnlwgt` 1–2,000,000, `education-num` 1–16, `capital-gain` 0–99,999, `capital-loss` 0–4,356, `hours-per-week` 1–99.
- Adult categorical features: `workclass`, `education`, `marital-status`, `occupation`, `relationship`, `race`, `sex`, `native-country`.
- Housing features: use deliberately generous domain bounds so legitimate extreme rows in this dataset are not mislabelled as invalid: `MedInc` (0 < x ≤ 50), `HouseAge` 0–100, `AveRooms` (0 < x ≤ 200), `AveBedrms` (0 < x ≤ 50), `Population` (0 < x ≤ 100,000), `AveOccup` (0 < x ≤ 10,000), `Latitude` 32–42, `Longitude` −125 to −114. Use exclusive bounds where written “< x”; the schema format can store `valid_min_exclusive` / `valid_max_exclusive` if you prefer exactness, and must be consistent across schema, quality checks and tests. Verify on the raw data that zero rows violate these range bounds before freezing the schema; if any do, widen the domain bounds (not silently drop rows).
- Record the final chosen representation in `schema.json` and document it.

### `feature_importance.json`

```json
{
  "method": "permutation_importance",
  "split": "validation",
  "scoring": "roc_auc",
  "n_repeats": 10,
  "seed": 42,
  "features": [
    {"feature": "capital-gain", "mean": 0.0, "std": 0.0, "normalized": 1.0}
  ]
}
```

- Compute on the raw validation feature DataFrame using the final fitted pipeline.
- Scoring: `roc_auc` for Adult (positive class), `neg_root_mean_squared_error` for Housing.
- Normalisation: `normalized = max(0, mean) / max(max(0, mean) over all features)`; if all means are ≤ 0, all normalised values are `0.0`. Values lie in `[0, 1]` and the maximum is `1.0` when any positive importance exists.
- Store all features, including zero-importance ones.

### `baseline_metrics.json` and `test_metrics.json`

```json
{
  "model_key": "adult_logreg",
  "split": "reference",
  "row_count": 4800,
  "metrics": {
    "accuracy": 0.0,
    "precision": 0.0,
    "recall": 0.0,
    "f1": 0.0,
    "roc_auc": 0.0
  }
}
```

- `baseline_metrics.json` always uses `"split": "reference"` and is the comparison baseline for monitoring.
- `test_metrics.json` always uses `"split": "test"`. It is generated once after model selection and is not used for tuning.
- Classification metrics: accuracy, precision, recall, F1, ROC-AUC for the positive class. Use zero division handling deliberately (`zero_division=0` for precision/recall/F1). ROC-AUC is `null` with a note if the evaluated labels contain only one class.
- Regression metrics: `mae`, `rmse`, `r2`.

### `training_metadata.json`

Must include: dataset and source/attribution, cleaning decisions and duplicate counts, split counts and class balance (classification), candidate configurations and validation scores, selected candidate, selection metric, library versions, seed, creation time (UTC), and any known limitations.

## 3. Monitoring engine contract

The engine lives in `monitoring/`. It receives already-parsed data and trusted objects. It must not import FastAPI, SQLAlchemy or read upload paths. Pydantic models in `monitoring/contracts.py` are recommended so results serialise cleanly.

### Inputs

- `frame`: incoming DataFrame with string/object columns as parsed from CSV (CSV intake does not coerce feature types; the engine validates and coerces).
- `reference`: trusted reference DataFrame loaded from the artifact bundle.
- `schema`: contents of `schema.json`.
- `model`: trusted fitted scikit-learn pipeline loaded by the caller.
- `importance`: mapping `feature -> normalized importance`.
- `config`: ranking/drift/quality/performance configuration (candidate defaults in Section 5).

### Result structure

```text
MonitoringResult
├── quality: QualitySummary
├── drift: DriftSummary
├── prediction_drift: PredictionDriftResult | null
├── performance: PerformanceResult | null
├── overall: {score: float, severity: Severity, summary: str}
└── alerts: list[AlertCandidate]  # sorted by score descending, rank starts at 1
```

Every result must be JSON-serialisable. `Severity` values: `none`, `low`, `medium`, `high`, `critical`. `none` is used for passed checks and an alert-free run’s overall severity.

**QualityCheck**

```json
{
  "check_type": "missing_values | duplicate_rows | out_of_range | invalid_type | unseen_category | missing_column | unexpected_column | labels",
  "feature": "age",
  "passed": false,
  "metric_name": "missing_rate",
  "metric_value": 0.12,
  "threshold": 0.01,
  "severity": "medium",
  "message": "12.0% of values in age are missing.",
  "details": {}
}
```

- `feature` is `null` for batch-level checks.
- `metric_value` and `threshold` are finite numbers or `null` where a threshold does not apply.
- `QualitySummary`: `{issues_count, checks}` where `checks` includes both passed and failed checks so the dashboard can show clean checks too.

**Feature drift result**

```json
{
  "feature": "capital-gain",
  "feature_type": "numeric",
  "drifted": true,
  "drift_strength": 0.0,
  "tests": [
    {
      "test": "ks",
      "statistic": 0.0,
      "p_value": 0.0,
      "effect_size": 0.0,
      "psi": null,
      "normalized_effect": 0.0,
      "drifted": true,
      "details": {}
    },
    {
      "test": "psi",
      "statistic": null,
      "p_value": null,
      "effect_size": null,
      "psi": 0.0,
      "normalized_effect": 0.0,
      "drifted": true,
      "details": {"bin_edges": []}
    }
  ]
}
```

- Numeric features produce `ks` and `psi` tests. Categorical features produce `chi_square` and `psi` tests.
- `effect_size` is the KS statistic for numeric features and Cramér’s V for categorical features.
- `normalized_effect` is in `[0, 1]`: raw KS statistic or Cramér’s V for the respective test; `min(1, psi / psi_saturation)` for PSI.
- A stored `psi` value is the raw PSI (unbounded, ≥ 0 by construction up to floating point; clamp tiny negatives to 0).
- Feature `drifted = any(test.drifted)`. `drift_strength = max(test.normalized_effect)` if tests are available, else `0.0`.
- `DriftSummary`: `{drifted_features, features}`.
- A test that cannot be computed (for example, too few non-missing values or a constant numeric feature) must be represented honestly with `drifted: false`, no invented p-value, and an explanatory `details.reason`. Do not crash the whole run.

**Prediction drift**

`null` when the model cannot make predictions (for example, required feature columns are absent). Otherwise:

```json
{
  "available": true,
  "reason": null,
  "prediction_change": 0.0,
  "tests": [
    {
      "target_kind": "probability",
      "test": "ks",
      "statistic": 0.0,
      "p_value": 0.0,
      "effect_size": 0.0,
      "psi": null,
      "normalized_effect": 0.0,
      "drifted": false,
      "details": {}
    }
  ],
  "summary": {"mean": 0.0, "positive_rate": 0.0}
}
```

- Classification tests: positive-class probability (`ks`, `psi`) and predicted class (`chi_square`, `psi`).
- Regression tests: predicted value (`ks`, `psi`).
- `prediction_change = max(normalized_effect over tests)` when available; otherwise `null`.
- `summary` includes observed statistics of incoming predictions (for example mean, std, min, max, and positive rate for classification).

**Performance**

`null` unless the incoming file has a `target` column with a valid, non-missing label for every row. Otherwise:

```json
{
  "label_count": 500,
  "metrics": [
    {"name": "f1", "value": 0.0, "baseline_value": 0.0, "delta": 0.0, "degraded": false, "note": null}
  ]
}
```

- `delta = value - baseline_value`. For MAE/RMSE a positive delta is worse; the `degraded` flag handles direction.
- Undefined metrics (for example ROC-AUC with only one class present) keep `value: null`, `delta: null`, `degraded: false`, with a clear `note`. Never invent a value.
- Invalid target tokens count as missing labels; do not silently drop rows and report performance on a biased subset. No complete valid labels means `performance: null`.
- When performance is `null`, the reason belongs in quality checks/alert evidence, not in a fake metrics object.

**AlertCandidate**

```json
{
  "feature": "capital-gain",
  "alert_type": "feature_risk | data_quality | prediction_drift | performance_degradation",
  "severity": "high",
  "score": 0.0,
  "rank": 1,
  "title": "High risk: capital-gain",
  "reason_text": "capital-gain drifted strongly (...) and is a top-3 feature by validation importance.",
  "evidence": {}
}
```

- Only alerts at or above the alert threshold are returned. Database IDs and status are added by the backend, not by the engine.
- `reason_text` is built only from real evidence numbers/thresholds. Use plain language; no LLM and no jargon-only strings.
- Overall `score = max(alert.score)` or `0.0` when there are no alerts. Overall `severity` is the maximum alert severity, or `none` when there are no alerts.

## 4. Feature-specific rules

### Data quality (soft findings, do not crash a run)

| Check | Rule |
|---|---|
| `missing_column` | A required feature column is absent. Severity `critical`; prediction drift is `null`; drift is computed only for present features. |
| `unexpected_column` | A column not in features and not `target`. Flag and ignore for modelling. Severity starts at `low`. |
| `missing_values` | Per feature, share of raw cells that are blank or an accepted missing token (`""`, whitespace, and `?` for Adult), measured **before** numeric coercion. |
| `invalid_type` | Per feature, share of non-blank values that cannot be parsed as a finite number (numeric features only). Invalid values become unavailable (`NaN`) for drift and prediction, exactly like missing values, and are reported separately so they are not double-counted in the missing rate. |
| `out_of_range` | Per feature, share of successfully parsed numeric values outside the schema’s domain bounds. Exclude missing/invalid values from the denominator. |
| `unseen_category` | Per categorical feature, share of non-missing values not in `schema.allowed_values`. These remain valid strings for drift; they are flagged, not rejected. |
| `duplicate_rows` | Batch-level: count/share of rows duplicating an earlier row in the same incoming batch, compared with rate cut-offs in config. The reference split is de-duplicated, so its duplicate rate is zero; reference-based comparison is optional future work. |
| `labels` | Batch-level: if `target` is absent, this check is informational and **passes** with severity `none` (`passed=true`, message that measured performance is unavailable because no true labels were supplied) so an ordinary unlabeled batch never triggers an alert. If `target` is present but has any missing/invalid label, the check **fails** with severity `low` (candidate default) and explains why performance is `null`. If every label is valid, it passes. |

Severity from a rate should be driven by configurable cut-offs. Candidate defaults (tune later on validation): missing rate low ≥ 1%, medium ≥ 5%, high ≥ 15%, critical ≥ 30%; invalid-type and unseen-category rates low ≥ 1%, medium ≥ 5%, high ≥ 15%, critical ≥ 30%; out-of-range low ≥ 0.5%, medium ≥ 2%, high ≥ 5%, critical ≥ 10%; duplicates low ≥ 0.5%, medium ≥ 2%, high ≥ 5%, critical ≥ 10% of rows (the reference split is de-duplicated, so its duplicate rate is zero). Put these in the ranking config, not scattered as unnamed constants.

Drift tests use non-missing values only. Missingness itself is reported by quality checks and enters the risk score through `quality_f`.

### Drift tests

- Numeric KS: two-sample KS test (`scipy.stats.ks_2samp`) on reference vs incoming non-missing values. `effect_size = statistic`. Test flagged when `(p_value < alpha and effect_size >= min_effect) or (psi >= psi_threshold)`.
- Categorical chi-square: contingency table after reducing categories. Keep reference categories whose reference count is at least `min_category_count` (candidate default 20); map every other reference category **and all unseen incoming categories** into one `__OTHER__` bucket. Run chi-square without Yates correction. `effect_size = sqrt(chi2 / n)` = Cramér’s V for a 2×k table. Record a warning in `details` when any expected cell count is below 5. Flag using the same rule as numeric features, using `effect_size` from this test.
- Numeric PSI: freeze bin edges from the reference split (candidate: deciles with duplicate quantiles removed, outer edges −∞/+∞). Incoming values use those same edges. Candidate default: shift any zero bin proportion by a small epsilon and renormalise both distributions before computing `sum((p - q) * ln(p / q))`; document the exact epsilon and verify PSI = 0 for identical distributions. Sparse bins should be merged or handled so a tiny reference bin does not explode PSI; whatever you choose must be documented and unit tested.
- Categorical PSI: keep reference categories with share ≥ `min_category_share` (candidate 1%), map rare reference categories and all unseen incoming categories to `__OTHER__`; use the same zero-handling and formula as numeric PSI.
- PSI bins/categories are derived from **reference only**, never from incoming data.
- Candidate defaults: `alpha = 0.05`, `min_effect = 0.10`, `psi_threshold = 0.25`, `psi_saturation = 0.50`, minimum non-missing sample size `20` per side. Tune these on validation in Phase 3 and freeze.

### Ranking and alert generation

For each feature `f` with usable risk inputs:

```text
S_f = (w_d * drift_f + w_q * quality_f + w_p * prediction_change)
      * (importance_floor + (1 - importance_floor) * importance_f)
```

- `drift_f = feature.drift_strength` in `[0, 1]`.
- `quality_f = severity_score(q_f)`, where `q_f` is the maximum severity among feature-level quality checks for `f` and `severity_score(none/low/medium/high/critical) = 0 / 0.25 / 0.5 / 0.75 / 1.0`.
- `prediction_change` is the batch-level value in `[0, 1]`, or `0.0` when prediction drift is unavailable.
- `importance_f` is the normalised validation permutation importance in `[0, 1]`.
- Candidate defaults: `w_d = 0.5`, `w_q = 0.3`, `w_p = 0.2`, `importance_floor = 0.25`, `alert_threshold = 0.20`, severity bands: `medium ≥ 0.30`, `high ≥ 0.50`, `critical ≥ 0.70`; alerts between the alert threshold and 0.30 are `low`.
- If there is no prediction drift result, do not silently reweight the formula for feature alerts; `p = 0`. (Weights are tuned with the normal cases that have prediction output.)

Alert rules:

1. **`feature_risk`**: one per feature whose `S_f` is at least `alert_threshold`. Skip features with a `missing_column`; those get a critical `data_quality` alert instead. Rank all alerts together by score descending (tie-break: alert type order `data_quality`, `performance_degradation`, `prediction_drift`, `feature_risk`, then feature name).
2. **`data_quality` batch-level alerts**: critical for `missing_column` (score `1.0`); failed `unexpected_column`, `duplicate_rows`, or `labels` checks create alerts using `severity_score(severity)`. Do not create a duplicate batch-level alert for a feature that already has a `feature_risk` alert unless the check is critical and distinct (for example, missing column).
3. **`prediction_drift`**: created when prediction drift is available and any prediction test is flagged; `score = prediction_change`. It is additional evidence even if feature alerts exist.
4. **`performance_degradation`**: created when any metric in a non-null performance result is flagged `degraded`; its score is `min(1.0, max over degraded metrics of drop / (3 × margin))` using the same margin definition as the degradation check (relative margin for MAE/RMSE, absolute otherwise). Tune the margins and the `3 ×` scaling on validation; keep the final rule in config and document it.

### Performance degradation checks

- Higher is better: accuracy, precision, recall, F1, ROC-AUC, R². Degraded when `baseline - value > margin`.
- Lower is better: MAE, RMSE. Candidate default: degraded when relative increase `(value - baseline) / max(baseline, tiny) > relative_margin`.
- Candidate defaults: absolute margins 0.03 for accuracy/precision/recall/F1/ROC-AUC, 0.05 for R²; relative margin 0.10 for MAE/RMSE. Tune on validation.

## 5. Ranking config shape

Keep one JSON-serialisable config object used by Phase 2 defaults and Phase 3 tuning. Suggested shape:

```json
{
  "version": "candidate-v1",
  "drift": {"alpha": 0.05, "min_effect": 0.10, "psi_threshold": 0.25, "psi_saturation": 0.50, "min_numeric_sample": 20, "min_category_count": 20, "min_category_share": 0.01, "psi_epsilon": 0.000001},
  "quality": {"missing_rate": [0.01, 0.05, 0.15, 0.30], "invalid_type_rate": [0.01, 0.05, 0.15, 0.30], "unseen_category_rate": [0.01, 0.05, 0.15, 0.30], "out_of_range_rate": [0.005, 0.02, 0.05, 0.10], "duplicate_rate": [0.005, 0.02, 0.05, 0.10]},
  "ranking": {"w_drift": 0.5, "w_quality": 0.3, "w_prediction": 0.2, "importance_floor": 0.25, "alert_threshold": 0.20, "severity_bands": {"medium": 0.30, "high": 0.50, "critical": 0.70}},
  "performance": {"abs_margin": {"accuracy": 0.03, "precision": 0.03, "recall": 0.03, "f1": 0.03, "roc_auc": 0.03, "r2": 0.05}, "rel_margin": {"mae": 0.10, "rmse": 0.10}}
}
```

The rate arrays mean `[low, medium, high, critical]` lower thresholds. Final values are chosen only from validation trials and then frozen. A run stores the config version/hash used.

## 6. Database tables

SQLite through SQLAlchemy. All timestamps are UTC.

| Table | Columns that must exist | Notes |
|---|---|---|
| `models` | `id`, `name`, `model_key`, `version`, `dataset`, `task_type`, `artifact_path`, `reference_path`, `schema_json`, `importance_json`, `baseline_metrics_json`, `created_at` | Unique `(model_key, version, name)` or similar; paths are server-side |
| `monitoring_runs` | `id`, `model_id`, `batch_name`, `original_filename`, `stored_path`, `row_count`, `labels_available`, `status`, `overall_score`, `overall_severity`, `thresholds_json`, `created_at`, `completed_at` | Status values: `completed`, `failed` |
| `quality_results` | `id`, `run_id`, `check_type`, `feature`, `passed`, `metric_name`, `metric_value`, `threshold`, `severity`, `message`, `details_json` | All checks, passed or failed |
| `drift_results` | `id`, `run_id`, `feature`, `feature_type`, `test_name`, `statistic`, `p_value`, `effect_size`, `psi`, `normalized_effect`, `drifted`, `details_json` | One row per feature/test |
| `prediction_results` | `id`, `run_id`, `target_kind`, `test_name`, `statistic`, `p_value`, `effect_size`, `psi`, `normalized_effect`, `drifted`, `details_json` | Rows only when prediction drift is available |
| `performance_results` | `id`, `run_id`, `metric_name`, `value`, `baseline_value`, `delta`, `degraded`, `note` | Rows only when complete valid labels were provided |
| `alerts` | `id`, `run_id`, `feature`, `alert_type`, `severity`, `score`, `rank`, `title`, `reason_text`, `evidence_json`, `status`, `created_at`, `updated_at` | `status`: `open`, `acknowledged`, `resolved` |

Use foreign keys with `ON DELETE CASCADE` where appropriate, enable SQLite foreign keys on every connection, and index `monitoring_runs.model_id`, `monitoring_runs.created_at`, and every `run_id`/`model_id` lookup column.

## 7. API contract

Base prefix: `/api`. JSON except uploads. Errors:

```json
{"detail": {"code": "CSV_TOO_LARGE", "message": "CSV exceeds the 5 MB upload limit.", "issues": []}}
```

Use the same envelope for validation errors if practical. Status codes: `400` bad request, `404` missing resource, `409` invalid status transition, `413` too large, `415` unsupported media type, `422` malformed CSV or semantically invalid request, `500` unexpected server error (without leaking internals).

### Endpoints

| Method + path | Request | Response |
|---|---|---|
| `GET /api/health` | — | `{"status":"ok"}` |
| `GET /api/models` | — | `{"items":[ModelCard]}` |
| `POST /api/models` | JSON `{name, model_key, version}` | `201` ModelCard |
| `GET /api/models/{id}` | — | ModelDetail (ModelCard + schema + importance + baseline_metrics) |
| `POST /api/monitoring-runs` | multipart: `model_id`, `batch_name`, `file` (CSV, required) | `201` RunDetail |
| `GET /api/monitoring-runs` | query `model_id?`, `limit?` (default 20, max 100), `offset?` | `{items:[RunSummary], total}` newest first |
| `GET /api/monitoring-runs/{id}` | — | RunDetail |
| `GET /api/alerts` | query `model_id?`, `status?`, `limit?`, `offset?` | `{items:[Alert], total}` sorted by newest run then rank |
| `PATCH /api/alerts/{id}` | JSON `{"status":"acknowledged"}` or `"resolved"` | Updated Alert |
| `GET /api/dashboard/summary` | query `model_id?` | See below |
| `GET /api/experiments/summary` | — | Contents of the generated `experiments/results/summary.json` (must include `generated_at`, `frozen_config_hash`, `scope_notes`, `strategies`, `datasets`, `main_label_free`, `main_label_aware`, `delay`, `scenario_metadata`); `404`/`503` with clear message if not generated yet, never fake data |

Allowed alert transitions: `open → acknowledged`, `open → resolved`, `acknowledged → resolved`. Anything else is `409`.

**ModelCard**

```json
{"id": 1, "name": "Adult income demo", "model_key": "adult_logreg", "version": "v1", "dataset": "adult_income", "task_type": "classification", "baseline_metrics": {}, "created_at": "2026-01-01T00:00:00Z"}
```

No artifact paths in responses.

**RunDetail**

```json
{
  "id": 7,
  "model_id": 1,
  "batch_name": "week-01",
  "status": "completed",
  "row_count": 500,
  "labels_available": false,
  "overall": {"score": 0.0, "severity": "none", "summary": "No actionable changes detected."},
  "data_quality": {
    "issues_count": 0,
    "checks": [
      {"check_type": "missing_values", "feature": "age", "passed": true, "metric_name": "missing_rate", "metric_value": 0.0, "threshold": 0.01, "severity": "none", "message": "No missing values in age.", "details": {}}
    ]
  },
  "drift": {
    "drifted_features": 0,
    "features": [
      {"feature": "age", "type": "numeric", "drifted": false, "drift_strength": 0.0, "tests": [
        {"test": "ks", "statistic": 0.0, "p_value": 0.0, "effect_size": 0.0, "psi": null, "normalized_effect": 0.0, "drifted": false, "details": {}},
        {"test": "psi", "statistic": null, "p_value": null, "effect_size": null, "psi": 0.0, "normalized_effect": 0.0, "drifted": false, "details": {}}
      ]}
    ]
  },
  "prediction_drift": null,
  "performance": null,
  "alerts": [],
  "created_at": "2026-01-01T00:00:00Z",
  "completed_at": "2026-01-01T00:00:02Z"
}
```

JSON example values are illustrative shapes, not results.

**RunSummary**

```json
{"id": 7, "model_id": 1, "batch_name": "week-01", "status": "completed", "row_count": 500, "labels_available": false, "overall": {"score": 0.0, "severity": "none"}, "alerts_count": 0, "created_at": "2026-01-01T00:00:00Z"}
```

**Alert**

```json
{"id": 11, "run_id": 7, "feature": "capital-gain", "alert_type": "feature_risk", "severity": "high", "score": 0.0, "rank": 1, "title": "High risk: capital-gain", "reason_text": "...", "evidence": {}, "status": "open", "created_at": "2026-01-01T00:00:00Z", "updated_at": "2026-01-01T00:00:00Z"}
```

**Dashboard summary**

```json
{
  "models_count": 2,
  "runs_count": 10,
  "open_alerts_by_severity": {"critical": 0, "high": 0, "medium": 0, "low": 0},
  "latest_runs": [],
  "top_open_alerts": []
}
```

Filtered by `model_id` when provided. Only real stored data.

### Upload rules

- Accept CSV bytes only; read at most `5 MB + 1 byte` and reject with `413` if the limit is exceeded. Do not trust `Content-Length` alone.
- Decode as UTF-8 (UTF-8 with BOM acceptable); reject undecodable bytes with `422`.
- Parse with a strict CSV parser. Reject empty files, header-only files, zero-column rows, duplicate headers, blank headers, more than 20,000 data rows, and more than 100 columns. Reject CSV with unclosed quotes as malformed.
- `batch_name`: stripped, 1–100 characters. `model_id` must exist. `original_filename` is stored for display only; never used to build a filesystem path.
- Store accepted uploads under a server-generated UUID filename inside `data/uploads/`. This directory is never served statically.
- Missing required feature columns, bad feature values, unexpected columns and bad target values are **soft** monitoring findings (a stored run with quality alerts), not 422s. Structural CSV failures are 4xxs. This distinction is tested.
- There is no model upload endpoint. There is no endpoint that accepts artifact paths, joblib files or reference CSVs.

## 8. Evaluation protocol summary

Full instructions: `PHASE_3_EXPERIMENTS_AND_ALERTS.md`.

- Tuning trials use batches drawn only from **validation**; final trials use only **test**, after settings are frozen and saved.
- Every trial: 10 batches of 500 rows. Injection onset at batch 4 for abrupt scenarios. Final evaluation: 30 fixed seeds; tuning: 10 fixed seeds. Seeds for tuning and final evaluation are disjoint. Batch size can be reduced only before tuning starts and must be reported.
- Fix the split seed before creating data. Draw every batch independently from the phase’s source split **without replacement within that batch** (so a normal batch has no accidental duplicate rows); batches within a trial may overlap. Use a dedicated NumPy generator per trial and document the rule. For gradual mixtures, sample without replacement within each source pool.
- Scenarios: `normal`, `sudden_drift`, `gradual_drift`, `missing_values`, `prediction_shift`, `concept_drift`, `unimportant_drift`. Nuisance (`unimportant_drift`) batches are negatives for actionable evaluation; raw drift flags on them are reported separately.
- Metrics are batch-level: precision, recall, false-positive rate, detection delay in batches, per-scenario detection rate, plus optional top-alert hit rate. Report per-trial mean ± standard deviation and pooled counts.
- Label-free view: all strategies see feature tables only (no target); Evidently is compared here on data drift. Its pooled table excludes `concept_drift`, which is reported separately as unobservable by design in that view. Label-aware view: full system including performance monitoring when labels exist; its pooled table includes all seven scenarios. Report both.
- Shared drift-test calibration: tune `(alpha, min_effect, psi_threshold)` once on validation by the batch F1 of the any-drift decision (tie-break lower FPR, then higher recall, then documented grid order). Freeze these cut-offs and use them for any-drift, drift-size-only and ModelGuard. One shared config is tuned for both datasets.
- Strategies: any-drift is fixed by the shared flags; drift-size-only tunes its max-effect threshold; ModelGuard tunes weights, importance floor and alert threshold (plus performance margins in the label-aware view); Evidently tunes its drift-share threshold. Select by validation F1, tie-break lower FPR, higher recall, then pre-declared grid order. Freeze all configs and record the hash before touching test.
- Detection delay counts batches from onset to first alert at or after onset (0 = first injected batch). Undetected trials are reported as `undetected`; never silently dropped or assigned a fake finite delay.
