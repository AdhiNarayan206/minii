# Phase 1 — Data and Baseline Models

**Weeks:** 1–2  
**Purpose:** produce trustworthy data and two baseline models that ModelGuard will monitor. Everything later depends on this phase being clean.

**Read first:** `BUILD_GUIDE.md`, `CONTRACTS.md` Sections 1–2.

## Phase outcomes

By the end of Phase 1 you must have:

1. Raw Adult Income and California Housing data in `data/raw/`, with source and cleaning facts recorded.
2. Cleaned, de-duplicated, disjoint splits in `data/splits/` (`train`, `validation`, `reference`, `test` for each dataset).
3. A fitted Adult logistic-regression pipeline and a fitted California Housing random-forest pipeline.
4. A complete artifact bundle for each model under `data/artifacts/{model_key}/v1/`, plus `data/artifacts/catalog.json`.
5. Real baseline metrics (reference split) and one-time test metrics, saved as JSON and shown in a short report.
6. Validation permutation importance saved for every feature.
7. Unit and integration tests that pass.
8. A filled Phase 1 section in `docs/PROGRESS_LOG.md`.

Do not create API, database, frontend or monitoring engine files in this phase.

## What you should understand before coding

Write one or two sentences of your own notes on each:

- Why train, validation, reference and test are four different things.
- What data leakage is and at least three ways it can happen in this project.
- Why removing exact duplicates before splitting matters here.
- Why accuracy alone is weak on Adult Income (class balance is roughly 76% / 24%).
- What a scikit-learn `Pipeline` guarantees when saving and loading a model.
- What permutation importance measures, and two weaknesses of it.
- Why monitoring uses reference-split metrics as the baseline, not test metrics.

## Suggested slices (1–3 hours each)

| Slice | Output | Minimum test |
|---|---|---|
| 1. Environment and skeleton | `.venv`, `.gitignore`, `pyproject.toml`, package folders | `pytest` runs (even with no tests yet or one import test) |
| 2. Download and inspect Adult | raw files + inspection notes | none yet; record real row/column counts |
| 3. Download and inspect Housing | raw CSV + inspection notes | none yet |
| 4. Clean, de-duplicate, split | split CSVs + split metadata | disjointness, sizes, determinism, no duplicates |
| 5. Metrics module | metric functions | known synthetic values |
| 6. Train Adult baseline | Adult artifact bundle | artifact loads and predicts; metrics finite |
| 7. Train Housing baseline | Housing artifact bundle | artifact loads and predicts; metrics finite |
| 8. Permutation importance | importance JSON for both | feature count and normalisation checks |
| 9. Catalog and report | `catalog.json`, `docs/phase1_baseline_report.md`, log | full pytest run; report numbers match JSON |

## Slice 1 — Environment and skeleton

Follow Section 4 of `BUILD_GUIDE.md`.

Create only the files and folders needed now:

```text
.gitignore
pyproject.toml
ml_pipeline/
  __init__.py
  data/
    __init__.py
    sources.py        # download/load raw data and save raw copies
    clean.py          # cleaning rules shared later with monitoring
    split.py          # split creation and validation
    schema.py         # schema building
  evaluate.py
  importance.py
  train_classifier.py
  train_regressor.py
  train_all.py
  tests/
    __init__.py
    test_split.py
    test_evaluate.py
    test_artifacts.py
```

Exact file names inside `ml_pipeline/` are yours; keep the responsibilities separate. A reasonable command style:

```powershell
python -m ml_pipeline.data.sources
python -m ml_pipeline.data.split
python -m ml_pipeline.train_all
pytest ml_pipeline/tests -q
```

Use `python -m ...` so imports resolve from the project root without notebook hacks.

**Check:** `git status` does not show `.venv` or `data/`. If using Git, make the first commit after the skeleton.

## Slice 2 — Adult Income: download, inspect, record

### Source

Try the current UCI Adult page first:

- Landing page: `https://archive.ics.uci.edu/dataset/2/adult`
- Download the ZIP from the current page or API. Do not use the old `archive.ics.uci.edu/ml/machine-learning-databases/adult/...` URL that failed with an expired certificate. Do not disable TLS verification to work around it.

Acceptable alternative if UCI download is blocked: OpenML Adult version 2 through scikit-learn:

```python
from sklearn.datasets import fetch_openml
adult = fetch_openml(name="adult", version=2, as_frame=True, parser="auto")
```

If you use OpenML, record that in metadata and inspect the returned target column name and labels carefully — do not assume they match the raw UCI files. Whichever source you use, save raw copies in `data/raw/adult/` (for example `adult.data`, `adult.test` or `adult_openml.csv`), plus a short `SOURCE.md` with the URL, access date, file names, row counts and any license/attribution note.

**Stop and ask the mentor** if both sources fail or if the row count does not match the expected 48,842 raw rows. Do not silently switch to a different dataset.

### Known raw-file pitfalls

The classic UCI files (`adult.data`, `adult.test`) have:

- no header row; column names must be supplied in the correct order;
- leading spaces around values; strip them;
- `?` for missing values in categorical columns;
- labels with trailing dots in `adult.test` (for example `<=50K.`), which must be normalised to `<=50K` / `>50K`;
- a junk first line in `adult.test` that is not a data row (check it before skipping).

If you use OpenML, some of these may already be handled or represented differently. Inspect; do not copy cleaning code blindly.

### What to record from inspection

- Raw shape and columns; target label counts.
- Counts of `?`/missing per column.
- Exact duplicate row count (all columns including target).
- Numeric ranges (min/max) and categorical value counts.
- Oddities you find. If something surprises you, note it before deciding.

Decision already made in `CONTRACTS.md`: pool both raw files if using classic UCI, normalize labels, then remove **exact duplicate rows across all columns** before splitting. Record duplicates removed. Do not drop rows containing `?`; missing values are handled by the model pipeline and are part of what ModelGuard will monitor.

## Slice 3 — California Housing: download, inspect, save

```python
from sklearn.datasets import fetch_california_housing
housing = fetch_california_housing(as_frame=True)
```

This returns 20,640 rows, 8 numeric features and target `MedHouseVal`; it may download to the scikit-learn cache on first use. Combine `housing.data` and `housing.target` into one DataFrame, save it as `data/raw/california_housing/california_housing.csv`, and write `SOURCE.md` with source, access date and the fact that the target is in $100,000 units with values capped near 5.00001.

Inspect and record: shape, missing values, duplicates, numeric ranges, quantiles, target distribution. Decide nothing about preprocessing yet; just observe.

## Slice 4 — Clean, de-duplicate, split

### Cleaning requirements

- Adult: correct column names, strip whitespace, normalize target labels, convert `?` to a real missing value (`NaN`) **only after** you have counted how many there were. Keep feature values otherwise as raw strings/numeric columns as appropriate. Rename target to `target`.
- Housing: ensure all 8 features are numeric, rename target to `target`.
- Drop exact duplicate rows (after whitespace/target normalization) before splitting. Record removed counts.
- Do not impute, scale, encode, winsorize or otherwise transform feature values before splitting.
- Do not balance classes or resample.

### Split recipe (seed 42)

Goal: 60% train, 15% validation, 10% reference, 15% test.

1. From all cleaned, de-duplicated rows, split off **test** with fraction `0.15` (stratify by target for Adult; no stratification for Housing).
2. From the remaining rows, split off **reference** with fraction `0.10 / 0.85` (≈ 0.11765) of the remainder.
3. From the remaining rows, split off **validation** with fraction `0.15 / 0.75 = 0.20` (stratify Adult).
4. The rest is **train**.

Use `random_state=42` at every stage. Check the resulting counts add up and are close to 60/15/10/15. Save all four CSVs plus a machine-readable split manifest (seed, fractions, row counts, duplicate removals, target rates, column lists).

**Why this order?** Each row is assigned once, splits are easy to audit, and test/reference are isolated before any model sees data. Stratification keeps the Adult positive rate similar across splits.

### Tests to write (`test_split.py`)

Use small synthetic DataFrames for the unit tests; run integration checks on real splits.

1. Row counts across the four splits sum to cleaned row count.
2. No exact feature+target tuple appears in more than one split, for either dataset.
3. Sizes match the target proportions within integer rounding (for example ±1 row).
4. Running the split twice with seed 42 gives identical saved content; a different seed gives different assignment (for synthetic data).
5. Adult target rate in each split is within a small tolerance of the overall rate; each split contains both classes.
6. After cleaning, Adult target values are only `<=50K` and `>50K`; housing target is numeric with no missing values.
7. `target` is the only target column and is not in the feature list.
8. Missing `?` counts were preserved as missing values, not turned into the string `"?"` or into an invented category.

### Real checks to run

After generating real splits, print a table with dataset, split, rows, feature count, missing-cell count and (Adult) positive rate. Compare with `manifest.json`. Paste real numbers into the log.

**Pitfall:** `train_test_split` shuffles and returns reindexed rows. Reset indices for saved CSVs, but do not accidentally use index labels to argue disjointness. Test disjointness on actual feature+target row content.

## Slice 5 — Metrics module (`ml_pipeline/evaluate.py`)

Implement pure functions that take true labels, predicted labels and/or scores and return plain floats. Keep them separate from scikit-learn training code so tests can cover edge cases and Phase 2 can reuse the definitions if helpful.

- Classification: `accuracy`, `precision`, `recall`, `f1`, `roc_auc` for positive label `>50K` (encoded as 1 internally; mapping must be explicit).
- Regression: `mae`, `rmse`, `r2`.

Rules:

- Precision/recall/F1 use zero-division handling `0.0` explicitly.
- ROC-AUC needs both classes in the evaluated labels. If only one class exists, return `None` and record a reason in the calling report; do not convert it to 0 or 1 silently.
- Use scikit-learn implementations (`sklearn.metrics`) so definitions are standard, but write a test with a tiny hand-calculated example so you know the arguments are right.
- Add a helper that takes a task type, y_true, predictions, positive label and baseline metrics, and returns `{name, value, baseline_value, delta, degraded}` or plain metrics for Phase 1. Keep degradation logic for Phase 2 optional; Phase 1 only needs metric values.

Tests (`test_evaluate.py`):

- Tiny classification example where you calculate accuracy, precision, recall and F1 by hand.
- ROC-AUC for a perfectly separated synthetic case equals 1.0; reversed scores gives 0.0; single-class labels return `None`.
- Regression example where you calculate MAE, RMSE and R² by hand (for example y true `[1, 2, 3]`, predicted `[1, 2, 4]`).
- All returned floats are finite.

## Slice 6 — Adult baseline model

### Pipeline

Build one scikit-learn `Pipeline` that contains all preprocessing:

- Numeric columns (`age`, `fnlwgt`, `education-num`, `capital-gain`, `capital-loss`, `hours-per-week`): median imputation, then standard scaling.
- Categorical columns (`workclass`, `education`, `marital-status`, `occupation`, `relationship`, `race`, `sex`, `native-country`): most-frequent imputation, then one-hot encoding with `handle_unknown="ignore"`.
- Classifier: `LogisticRegression(max_iter=2000, random_state=42, solver="lbfgs")`. Keep `random_state` fixed.

Fit only on `train`. Validation is used only to compare a **small, pre-declared** set of candidates. Do not tune on reference or test.

### Candidate set (keep it small)

Four candidates only:

| Candidate | `C` | `class_weight` |
|---|---|---|
| A | 0.1 | `None` |
| B | 1.0 | `None` |
| C | 0.1 | `"balanced"` |
| D | 1.0 | `"balanced"` |

Evaluate each fitted candidate on validation. Primary selection metric: **F1 for the positive class `>50K`** (higher is better). Tie-break: ROC-AUC (higher), then candidate order A→D. Record all four validation scores in `training_metadata.json`. Do not add more grid points after looking at test. Keep the selected model trained on `train` only; do not refit on train+validation in v1.

Class imbalance note: with ~76% `<=50K`, a model can get high accuracy while missing many positive cases. `class_weight="balanced"` often improves recall/F1 at some cost to accuracy/precision. Let validation scores decide, and report that trade-off honestly.

### What to evaluate and save

- After selecting the candidate, compute **baseline metrics on the reference split** → `baseline_metrics.json`.
- Compute **test metrics once** on the test split → `test_metrics.json`. Do not change candidates, features, thresholds or anything after seeing this file for v1. If you later change the model, create `v2` and evaluate fresh.
- Save the fitted pipeline with `joblib.dump` to the artifact bundle.
- Build `schema.json` from the contract. `valid_min`/`valid_max` are domain validity bounds; `observed_min`/`observed_max` come only from the training split. `allowed_values` come from the reference split (sorted list) so they describe expected categories, not training-only quirks.
- Save `reference.csv` (features + target) into the bundle; it is the trusted monitoring reference.

## Slice 7 — California Housing baseline model

### Pipeline

- All 8 features are numeric. Include a median imputer in the pipeline as a safety step even if there are no missing values, then `RandomForestRegressor(random_state=42, n_jobs=-1)`.
- Fit only on `train`.

### Candidate set

Four candidates only, using seed 42:

| Candidate | `n_estimators` | `min_samples_leaf` |
|---|---|---|
| A | 200 | 1 |
| B | 200 | 5 |
| C | 400 | 1 |
| D | 400 | 5 |

Select by **validation RMSE** (lower is better); tie-break by validation MAE, then candidate order. Record all candidate scores. Keep the selected model trained on `train` only.

Then save `baseline_metrics.json` on reference and `test_metrics.json` once on test, exactly as for Adult. Runtime should be manageable on this dataset; if it is very slow, use `n_jobs=-1` for fitting and report actual runtime.

## Slice 8 — Permutation importance on validation

For each final fitted pipeline:

- Use raw validation features `X_val` (original column names) and `y_val`; encode the Adult target so `>50K` is the positive class `1` for scoring.
- Classifier scoring: `roc_auc`; regressor scoring: `neg_root_mean_squared_error`.
- `n_repeats=10`, `random_state=42`; `n_jobs=-1` is fine if deterministic and supported.
- Store all features, raw mean, raw std and normalized importance using `CONTRACTS.md` rules.

Sanity checks:

- One entry per raw feature (14 Adult, 8 Housing), no one-hot dummy names.
- Normalised values lie in `[0, 1]` and the max is 1.0 if any raw mean is positive.
- Negative raw means are clipped to zero for normalisation; keep the raw mean so the clipping is visible.
- Do not drop low-importance features. They matter later for the unimportant-feature stress test.

Record the ranked list for both models in the baseline report. Do not assume which feature will be least important before you compute it. For Adult, both `education` and `education-num` are correlated; note that permutation importance can split credit between correlated features.

## Slice 9 — Catalog, report and Phase 1 gate

Create `data/artifacts/catalog.json` listing both bundles as in `CONTRACTS.md`. Write `docs/phase1_baseline_report.md` containing:

- Data source, access date, raw counts, duplicate removals, missing-value facts.
- Split table (rows, proportion, target rate where relevant).
- Candidate tables with validation scores (real numbers), chosen candidate and why by the stated rule.
- Reference baseline metrics and one-time test metrics (clearly labelled) for both models.
- Top and bottom features by normalised permutation importance for both models.
- Known limitations: synthetic/theoretical ceiling of Housing target, class imbalance, correlated Adult features, any download deviations.
- Exact commands to regenerate everything.

### Tests (`test_artifacts.py`, mark `integration`)

After generating artifacts, assert:

1. Catalog lists both expected bundles and every required file exists.
2. `joblib.load(model.joblib)` works; predicting a few reference rows returns the right number of outputs, probabilities in `[0, 1]` for Adult, finite predictions for Housing.
3. Loading the artifact and scoring the saved reference split reproduces `baseline_metrics.json` within tight tolerance (for example 1e-9). This proves the saved model and metrics agree.
4. `schema.json` feature names match the model’s expected raw input columns; `target` is not among features; counts are 14 and 8.
5. Feature importance covers exactly the feature list, normalised values are in `[0, 1]`, and max is 1.0 when any positive raw importance exists.
6. Baseline and test metrics have the required keys for the task, values are finite and in valid ranges (accuracy/precision/recall/F1/ROC-AUC/R² appropriate bounds; MAE/RMSE ≥ 0). Do not assert a specific accuracy or RMSE value.
7. Test metrics are labelled `"split": "test"` and baseline metrics `"split": "reference"`.

Run the full suite from the repository root:

```powershell
pytest ml_pipeline/tests -q
```

Paste the real summary line and any warnings into `docs/PROGRESS_LOG.md`.

## Phase 1 gate checklist

- [ ] Raw sources recorded; Adult row count reconciled with 48,842 before cleaning (or documented OpenML difference).
- [ ] Duplicate removals recorded; no exact duplicates remain.
- [ ] Four disjoint splits per dataset exist; sizes and Adult target rates verified.
- [ ] No preprocessing was fitted before splitting.
- [ ] Adult pipeline includes imputation + scaling + one-hot encoding; Housing pipeline includes imputation + random forest.
- [ ] Only the declared four candidates per model were compared on validation; selection rule followed.
- [ ] Baseline metrics are from reference; test metrics were computed once and labelled clearly.
- [ ] Artifacts contain model, schema, reference, importance, baseline metrics, test metrics and metadata.
- [ ] Permutation importance computed on validation for every raw feature.
- [ ] Baseline report contains only numbers copied from generated files.
- [ ] All Phase 1 tests pass; real pytest output pasted in the progress log.
- [ ] `docs/phase1_baseline_report.md` is complete.

## Viva questions for the Phase 1 review

Prepare answers to all six; the mentor will ask three.

1. Why can’t the test split also serve as the reference split? What would go wrong in monitoring?
2. You fit the imputer and one-hot encoder inside a pipeline. What leakage would occur if you fitted the encoder on all rows before splitting?
3. A model gets 80% accuracy on Adult but only 15% recall on `>50K`. Is that a good baseline for a monitoring demo? Explain using your real candidate results.
4. Why is Housing target `MedHouseVal` capped near 5.00001, and how might that affect RMSE and errors?
5. Permutation importance gave Adult `fnlwgt` a near-zero score. Does that prove `fnlwgt` is useless in every possible incoming population? Explain.
6. If someone changes one line of preprocessing later, which artifact files and checks tell you whether the saved baseline metrics still describe the saved model?

## Reporting back (copy-ready template)

```text
PHASE 1 REPORT — ModelGuard
1. Gate checklist: [paste checklist with done/not done]
2. Commands run and real output:
   - [command]
   [summary output]
   - pytest output: [paste]
3. Real results: [paste tables or point to docs/phase1_baseline_report.md]
4. Plain-language explanation (5–8 sentences, your own words):
5. Three things I found hard / any deviations from the guide:
6. Answers to the three viva questions asked:
```

Send this to the mentor and **stop**. Phase 2 starts only after review.
