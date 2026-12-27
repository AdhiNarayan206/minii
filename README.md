# ModelGuard — Intelligent ML Model Monitoring Platform

> **Project status:** planning complete; implementation is being done by the student, step by step, with mentor guidance. **No application code, models, or results exist yet.** This README previously described intended capabilities as if they were finished; it has been corrected.

ModelGuard is a local, zero-budget platform for monitoring two trusted models:

- **UCI Adult Income** — classification
- **California Housing** — regression

The intended system checks incoming data batches for data quality, feature drift (KS, chi-square, PSI with effect sizes), prediction drift and measured performance when true labels exist. Its main contribution to test is an alert-ranking method using drift size, feature importance, data-quality problems and prediction change, compared with “alert on any drift”, drift size alone and Evidently.

## Start here

**New here? Read [`docs/START_HERE.md`](docs/START_HERE.md) first.** It gives the reading order, one-time setup checklist, start/end-of-session routine, progress-log rules and first-week rhythm. Before your first push, also read [`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md).

| File | What it is |
|---|---|
| [`docs/START_HERE.md`](docs/START_HERE.md) | **Begin here.** Onboarding, reading order, session checklists, progress tracking, getting unstuck |
| [`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md) | Git/GitHub workflow: branches, commits, PRs, reviews, progress-log updates, phase gates |
| [`AGENTS.md`](AGENTS.md) | **Required for all AI coding agents.** Mentor Mode: agents guide and review; the student writes the code |
| [`docs/BUILD_GUIDE.md`](docs/BUILD_GUIDE.md) | Complete solo build guide: rules, setup, phases, gates |
| [`docs/CONTRACTS.md`](docs/CONTRACTS.md) | Single source of truth for data, artifacts, engine results, database and API contracts |
| [`docs/PHASE_1_DATA_AND_MODELS.md`](docs/PHASE_1_DATA_AND_MODELS.md) | Current phase: data, splits, baseline models, artifacts and tests |
| [`docs/PHASE_2_MONITORING_ENGINE.md`](docs/PHASE_2_MONITORING_ENGINE.md) | Next phase: quality, drift, prediction and performance engine |
| [`docs/PHASE_3_EXPERIMENTS_AND_ALERTS.md`](docs/PHASE_3_EXPERIMENTS_AND_ALERTS.md) | Experiment design, alert ranking, validation-only tuning and Evidently benchmark |
| [`docs/PHASE_4_API_AND_DASHBOARD.md`](docs/PHASE_4_API_AND_DASHBOARD.md) | FastAPI, SQLite, secure CSV intake and Next.js dashboard |
| [`docs/PHASE_5_DOCUMENTATION_AND_DEMO.md`](docs/PHASE_5_DOCUMENTATION_AND_DEMO.md) | Final validation, report, reproducibility and demo |
| [`docs/PROGRESS_LOG.md`](docs/PROGRESS_LOG.md) | **Shared evidence log.** Every contributor adds a dated entry per session; every work PR updates it |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | Checklist every PR must fill in (evidence, log update, learning check) |
| [`proposal.md`](proposal.md) | Original project proposal |

## Using AI coding assistants — Mentor Mode

This project is built by the student, not generated for them. Every AI coding agent working in this repository must read and follow [`AGENTS.md`](AGENTS.md):

- It explains concepts, asks questions, reviews code and tests, and gives hints one level at a time.
- It does **not** write application code, tests or configs, and does not run builds for the student by default.
- Overrides are allowed only when the student explicitly requests one and confirms; even then the student must be able to explain the result.
- `.github/copilot-instructions.md` and `CLAUDE.md` point to the same policy for those tools. For any other assistant, paste: *“Read AGENTS.md and the docs it lists. Follow Mentor Mode: guide me, do not write the code for me.”*

If an agent starts dumping a complete implementation without an explicit override, stop it and point it back to `AGENTS.md`.

## Working rules

- Follow the guide one phase at a time; stop at each phase gate for mentor review.
- No fake metrics, mock dashboard data or placeholder implementation.
- Tune thresholds on validation data only; test data is used once after settings are frozen.
- Performance metrics are shown only when complete true labels exist.
- Never load user-uploaded model files; every uploaded CSV is validated and size-limited.
- The platform is local-only in the core version: no authentication and no internet-facing deployment claims.

## Technology

Python, FastAPI, Pydantic, SQLAlchemy, SQLite, pandas, NumPy, SciPy, scikit-learn, pytest; Next.js, TypeScript, Tailwind CSS, Recharts; Evidently as a benchmark. Everything is free and open source and runs on a laptop.

## License and datasets

No license has been chosen yet. Dataset sources and attribution are recorded when the data is downloaded in Phase 1 (UCI Adult Income and scikit-learn California Housing).
