# Phase 5 — Documentation, Final Validation and Demo

**Weeks:** 9–10  
**Purpose:** make the finished system understandable, reproducible and honest. You are not “writing up at the end”; you are turning real evidence into a professional package.

**Read first:** all earlier phase notes, the experiment report and the progress log.

Do not add features in this phase unless every core gate from Phases 1–4 is already signed off. Optional ideas go in a “future work” section.

## Phase outcomes

1. A clean-room reproduction: from a fresh clone/copy and empty `data/`, documented commands regenerate data, artifacts, experiments, database and the running demo.
2. Final README that lets a stranger run the project and understand its status without asking you.
3. Final technical report with all required sections, real tables/figures, limitations and honest discussion.
4. Architecture/workflow diagram and evaluation tables that match the generated files.
5. Final regression tests pass; a recorded demo script and screenshots/recording exist.
6. Presentation slides with speaker notes.
7. Final progress log and mentored sign-off.

## 1. Reproducibility pass (do this first)

From a clean state (use a new copy of the repo or rename `data/` and `.venv` safely), follow only your README:

- Create/activate the virtual environment and install Python dependencies from the pinned file.
- Install frontend dependencies from `package-lock.json` with `npm ci`.
- Download/load raw data.
- Run Phase 1 preparation/training; confirm reference and test metrics match the committed report within tolerance (they should be deterministic with fixed seeds; if small numeric differences occur across machines/thread counts, document the tolerance and possible causes).
- Run Phase 3 validation tuning and final evaluation with the frozen seeds; confirm summary tables match within tolerance. If exact reproducibility is not possible (for example, library threading), record what varies and why; never copy old numbers into new outputs.
- Start backend, ensure DB initialises/seeds, start frontend, run the manual demo checklist.

Write down every missing step you discover and fix the README/scripts immediately. “It works on my machine because I remembered to…” is a README bug.

Useful commands to include and verify (adjust to your final module names):

```powershell
python -m pip install -r requirements.txt
python -m ml_pipeline.data.sources
python -m ml_pipeline.data.split
python -m ml_pipeline.train_all
python -m experiments.tune
python -m experiments.runner
pytest -q
cd frontend; npm run build
uvicorn backend.app.main:app --host 127.0.0.1 --port 8000
cd frontend; npm run dev
```

Pin all dependencies. Note Python version (3.13 tested) and Node version. State that `data/` is regenerated and not committed.

## 2. Final README structure

Replace the early-phase README with these sections:

1. **Title and one-paragraph description** — what ModelGuard does, who it is for, that it is a student prototype using public datasets.
2. **Current status** — what works (with real evidence) and what is not implemented. No aspirational claims.
3. **Screenshots** — 3–5 real screenshots (Overview, Run Detail with alerts, Alerts, Experiments). If data is from a demo batch, label it as demo data from the test split, not real users.
4. **Features** — data quality, drift with effect sizes, prediction drift, measured performance, ranked alerts, history/dashboard, experiments. Phrase drift honestly.
5. **Architecture** — short text plus the diagram (image or Mermaid).
6. **Datasets and split design** — sources, attribution, seed, clean/de-duplicate/removal counts, split proportions, why reference is separate, leakage rules.
7. **Models and baseline results** — Adult logistic regression and Housing random forest; real reference baseline and test metrics table copied from JSON; top/bottom important features; candidate selection summary.
8. **Monitoring method** — concise formulas for KS, Cramér’s V, PSI binning/zero handling, drift flags, risk score, severity bands, performance margins, alert rules. Link to `CONTRACTS.md`.
9. **Experiments and real results** — main tables (label-free and label-aware), delay, Evidently benchmark scope, key findings including negative/nuanced ones. Link to the report.
10. **Security and limitations** — no uploaded models, trusted catalog, CSV caps, local-only/no auth, synthetic drift limitations, no production claims.
11. **Quick start** — prerequisites, setup, data/model generation, run backend/frontend, run tests. Exact commands for PowerShell and any cross-platform equivalents.
12. **Project structure** — short tree with responsibilities.
13. **Reproducing results** — exact commands, runtime notes, seeds, where outputs go.
14. **Limitations and future work** — honest list; optional features not built go here.
15. **Team/mentor contribution and license/attribution** — solo build statement if accurate, dataset citations, open-source license note for your code if chosen.
16. **Viva FAQ** — 10 short questions with answers (leakage, why performance is null, PSI vs KS, false positives, security).

Check every number in the README against a generated file before committing.

## 3. Architecture and diagrams

Create `docs/architecture.md` with:

- **System context diagram:** offline training pipeline → trusted artifacts → FastAPI + engine + SQLite → Next.js dashboard; experiment runner reusing engine, Evidently adapter, result files.
- **Request sequence:** browser upload → FastAPI multipart → CSV intake checks → stored upload → run service → engine sections → single transaction → JSON response → dashboard.
- **Trust boundary diagram:** untrusted client inputs vs trusted catalog/artifacts; show exactly what never crosses.
- **Data split diagram:** raw → clean/de-dup → train / validation / reference / test with what each is used for.
- **Experiment flow:** validation trials → tune → freeze/hash → test trials once → summaries.

Use a simple drawing tool or Mermaid in Markdown. Label real commands/files. A reader should see that the uploaded file never chooses a model artifact.

## 4. Final technical report

Suggested 20–30 pages (concise is fine). Use your own words. Required sections and evidence:

1. **Abstract** — problem, method, key real result (including caveat if ModelGuard is not universally best).
2. **Introduction and objectives** — deployed model reliability, ModelGuard scope, four objectives.
3. **Background** — data drift vs concept drift, prediction drift, performance monitoring, KS, chi-square, PSI, effect size vs p-value, permutation importance, alert prioritisation. Cite sources (proposal references plus any papers/docs you actually read).
4. **Literature and tool review** — Evidently and at least one or two other monitoring approaches (for example NannyML) at a level you can explain. State what you benchmarked and what you did not.
5. **Data** — sources, cleaning, duplicates, split table, leakage controls, baseline candidate results, model selection, test results, importance, limitations.
6. **Methodology** — engine design, formulas, binning, zero handling, thresholds, risk score, comparators, Evidently adapter, config defaults vs tuned values.
7. **Experimental protocol** — scenarios with exact definitions, chosen top/bottom features, batches, seeds, tuning protocol, frozen hash, metrics formulas, delay definition, label-free/label-aware views.
8. **Results** — all tables from Phase 3 with real values, figures, uncertainty/variability, negative findings. Make the primary comparison answer explicit.
9. **Failure analysis and discussion** — concrete misclassifications, why they happened, what would change with different thresholds, whether unimportant-feature drift really stayed harmless, whether Evidently detected things you missed.
10. **Limitations and threats to validity** — synthetic injection realism, shared source pool, two datasets, single model per task, label delay not core, local app/no auth, SQLite, Evidently scope, importance caveats (correlated features, unstable for noisy models), tuning/overfitting risk with small validation trials, p-value sample-size issue, category merging.
11. **Security and ethics** — upload validation, trusted artifacts, no LLM/human data, social impact framed cautiously (no claims of safety certification), Housing/Adult fairness caveat if relevant (e.g., sensitive attributes in Adult; monitoring does not guarantee fairness).
12. **Conclusion and future work** — what you built, what the evidence supports, what remains.
13. **References** — proper links/citations; dataset and library versions.
14. **Appendix** — commands, config/hash, extra tables, link to code.

**Numbers discipline:** generate tables/figures from experiment outputs with a script where possible; do not retype values by hand without checking. Caption every table/figure with dataset, strategies and what the numbers mean. State pooled vs per-trial aggregation clearly.

**Writing discipline:** every claim should point to evidence. Avoid “significantly better” unless you ran a statistical test; for this project prefer descriptive language (“higher mean F1 on validation-tuned test trials”, “lower nuisance false-alert rate”, “no improvement observed”). Do not call synthetic drift “real-world drift”.

## 5. Figures to create from real data

Keep them clear and few:

- Architecture and request-flow diagrams.
- Split/usage diagram or table.
- Adult candidate F1 vs ROC-AUC on validation (small table may be enough) and top/bottom importance bars for both models.
- Experiment: per-scenario detection rate by strategy (grouped bar).
- Experiment: precision vs FPR scatter or normal vs nuisance false-alert rates (bar).
- Delay distribution/stacked counts for drift scenarios.
- Maybe dashboard screenshots.

Every figure generated from result CSV/JSON or real screenshots; no decorative fake charts.

## 6. Demo script and slides

### Live demo (8–10 minutes)

Rehearse on the real app with real batches:

1. **Problem (30s):** a model can silently degrade after deployment; drift alone is not failure.
2. **Setup (1 min):** show two registered models and their reference baseline metrics; explain the four splits briefly.
3. **Normal unlabeled batch (1 min):** upload; show quality/drift clean-ish, prediction summary, and clearly unavailable performance. Explain why you do not show accuracy.
4. **Harmless nuisance drift (1.5 min):** upload a batch where only a bottom-importance feature drifted. Show raw drift is detected but low priority / not alerted or ranked below, depending on your real results. Compare with the naive any-drift view.
5. **Harmful drift or missing values (1.5 min):** upload batch with top-feature drift or missing cells; show quality findings, drift table with p-value and effect size, ranked alerts and reason texts, charts/history.
6. **Labeled batch and concept drift (1.5 min):** show measured performance with labels; then show performance drop when relationship changed but inputs did not (or explain from experiment results if no live batch).
7. **Alerts and history (1 min):** acknowledge/resolve alert; restart or refresh; show persisted history and trend.
8. **Experiments (1.5 min):** show main comparison table and one failure case. State honestly whether ModelGuard won and on which metrics.
9. **Security (30s):** mention upload caps, trusted catalog, no model upload; show a rejected bad CSV if quick.

Have backup screenshots and result files in case live upload fails. Never hide a failure during Q&A; explain it.

### Slide outline (10–12 slides)

1. Title, team (solo), mentor/guide if appropriate, date.
2. Problem and why monitoring.
3. What ModelGuard is (and is not).
4. Architecture and trust boundary.
5. Data splits and leakage control.
6. Baseline models and real metrics.
7. Monitoring methods: quality, drift (effect sizes), prediction, performance-only-with-labels.
8. Our contribution: alert risk score and nuisance-drift hypothesis.
9. Experimental protocol (scenarios, validation tuning, seeds, metrics, Evidently).
10. Results: main comparison + delay + nuisance handling — real tables, honest verdict.
11. Failure cases and limitations.
12. Conclusion, lessons, future work, demo/screenshots link.

Speaker notes: one short paragraph per slide, facts only.

## 7. Final verification checklist

### Code and tests

- [ ] Fresh environment install from pinned files works.
- [ ] All unit/integration tests pass from the repo root.
- [ ] Frontend `npm run build` passes.
- [ ] No notebook-only logic needed for the demo; no uncommitted generated surprises.
- [ ] `.gitignore` excludes `.venv`, raw/split/artifact/upload data, DB files, `node_modules`, `.next`, `.env`.
- [ ] No secrets or personal data in repo, screenshots or demo uploads.
- [ ] `data/` can be deleted and regenerated by documented commands.

### Reproducibility and evidence

- [ ] Every README/report number matches generated JSON/CSV.
- [ ] Frozen config hash and seed lists recorded; validation and final seeds disjoint.
- [ ] Experiment report includes negative/weak findings and at least three concrete failure records.
- [ ] Progress log has real outputs for all five phases.
- [ ] README quick start tested from a clean terminal.
- [ ] Screenshots are current (match latest UI).

### Demo readiness

- [ ] Demo batches and model artifacts ready locally, plus backup screenshots.
- [ ] Backend and frontend start reliably; demo runs within time limit.
- [ ] You can explain every formula and every file you show.
- [ ] No claims of production readiness, guaranteed safety or “beats Evidently” without evidence.

### Final viva questions (prepare all; mentor picks any)

1. Show the path from an uploaded CSV to an alert on the dashboard. Where can it fail closed, and where does it store findings?
2. Why does `performance` stay `null` for an unlabeled batch, and what would be dishonest about filling it with the reference F1?
3. Explain PSI’s binning and zero handling, and why its value can blow up for a tiny category with no incoming count.
4. Your nuisance-drift scenario is synthetic. How did you verify performance stayed stable, and what real-world situation does it approximate?
5. If your main result shows any-drift has higher recall than ModelGuard, why would anyone still use ModelGuard? What does your data show about ranking/precision/FPR?
6. Which part of the experiment protocol most threatens the validity of your conclusions, and how would you fix it with another month?
7. How does the Web app avoid loading a malicious uploaded pickle/joblib, and how do you know no route can do so?
8. If deployed for real credit decisions tomorrow, what would be missing? (Labels delay, auth, fairness, reproducibility, scale, monitoring of the monitor, etc.)
9. What did you learn that surprised you, and what would you do differently in the first two weeks?
10. Which single extra experiment would most strengthen the paper’s claim, and why?

## 8. Phase 5 gate and final submission package

Prepare a final folder/zip or repository tag containing:

- Source code for all modules and frontend.
- `README.md`, `requirements.txt`/`pyproject.toml`, lockfiles.
- `docs/`: proposal, build guide/contracts, baseline report, engine notes, experiment report, architecture, final report (PDF if required), progress log.
- Small experiment result CSV/JSON and figures (not raw data/artifacts).
- Slides (PDF/PPTX) and demo screenshots/video if allowed.
- Reproduction commands tested on the final commit.

Send the mentor the final checklist, clean-room reproduction output, final test output, report PDF and a 3-minute summary of your honest key result. Then stop; optional improvements should be proposed and approved first.
