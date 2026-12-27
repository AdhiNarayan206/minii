# ModelGuard — Solo Build Guide

**Who this is for:** you, building ModelGuard yourself. The mentor guides, reviews and asks questions; you write every line of application code, run every command and record every real result.

**New to the repo? Start with `docs/START_HERE.md`**, then read this file and `docs/CONTRACTS.md`. Before your first commit/push, read `docs/CONTRIBUTING.md`. After that, work through the phase file you are currently on. Do not jump ahead.

## 1. What exists now

| Item | Status |
|---|---|
| `AGENTS.md` | **Required for every AI coding agent.** Mentor Mode policy: guide and review the student; do not write the application for them |
| `proposal.md` | Original proposal. This guide follows the approved architecture where it differs. |
| `README.md` | Short, honest project status. Replace it with the final README in Phase 5. |
| `docs/START_HERE.md` | Onboarding and reading order; start-of-session, end-of-session and phase-gate checklists |
| `docs/CONTRIBUTING.md` | Branch, commit, PR, review and shared progress-log workflow for GitHub |
| `.github/pull_request_template.md` | PR checklist: real evidence, log update, learning check and AI disclosure |
| `docs/BUILD_GUIDE.md` | This roadmap. |
| `docs/CONTRACTS.md` | Single source of truth for data, artifacts, engine results, database and API formats. |
| `docs/PHASE_1_DATA_AND_MODELS.md` … `PHASE_5_DOCUMENTATION_AND_DEMO.md` | Detailed instructions for each phase. |
| `docs/PROGRESS_LOG.md` | Your evidence log. Paste real command output here after every work session. |
| Application code | **None yet.** You will create it. |

Environment facts observed before work stopped:

- Python **3.13.5** is installed; `numpy`, `pandas`, `scipy`, `scikit-learn`, `joblib`, `pytest`, `fastapi`, `sqlalchemy` and `pydantic` are already present globally. Use a project virtual environment anyway.
- `fetch_california_housing` worked and returned 20,640 rows and 8 features.
- The old UCI URL `https://archive.ics.uci.edu/ml/machine-learning-databases/adult/...` failed with an expired-certificate error. Do **not** disable TLS verification. Use the current UCI download or OpenML as described in Phase 1.
- `evidently` is **not installed**. Add and pin it only in Phase 3.

## 1a. Working with AI coding agents (Mentor Mode)

This is a learning-first project. Any AI assistant used in this repo must follow **`AGENTS.md`**:

- **Default:** the agent teaches, asks questions, reviews your code and real output, and gives hints using a step-by-step hint ladder. It does not write application code, tests or configs, run builds/training for you, or commit your work.
- **Allowed:** the agent reads docs/code, explains concepts, helps debug errors you paste, reviews your tests and reports, and asks viva questions.
- **Override:** only if you explicitly write “Override Mentor Mode: implement <specific task>” and confirm after the agent warns you. Even then, scope is limited to that task and you must explain the result before the phase can be signed off.
- **Other tools:** `.github/copilot-instructions.md` and `CLAUDE.md` point to `AGENTS.md`. If an assistant does not read repository instructions automatically, start your first message with: *“Read AGENTS.md, docs/BUILD_GUIDE.md, docs/CONTRACTS.md and the current phase file. Follow Mentor Mode: guide me, do not write code for me.”*
- **If an agent ignores this:** stop it, do not paste its code into the project, and remind it of `AGENTS.md`. Learning to direct AI tools responsibly is part of the internship skill you are building.

The mentor reviewing your phase gates will ask you to explain your code. Code you cannot explain does not count as finished work.

## 2. Non-negotiable rules

These protect your grades, your resume and your honesty.

1. **No invented results.** Every number in a report, slide, dashboard or README must come from a file or command output you can rerun.
2. **No leakage.**
   - Split raw rows before any preprocessing.
   - Fit imputers, scalers and encoders on the training split only.
   - Use validation for model selection, alert weights, thresholds and margins.
   - Use test **once** for final model evaluation and once for final experiments after settings are frozen.
   - The reference split is for monitoring baseline behaviour; the test split is never your reference.
3. **Labels are optional, not guessed.** Performance metrics appear only when complete, valid true labels are present. Never estimate accuracy and present it as measured.
4. **Our models only.** Never load a model file uploaded by a user or referenced by a request path. The API accepts only a `model_key` and `version` from our catalog.
5. **All uploads are hostile until validated.** CSV only; UTF-8; maximum 5 MB, 20,000 rows, 100 columns; reject malformed CSV, duplicate/empty headers and oversized files. Never serve uploaded files as static content or execute their content.
6. **Drift is not failure.** A drift alert means “investigate”. Only measured metrics can say the model is performing worse.
7. **Build vertically.** Each session should end with one small working piece and at least one passing test. No placeholder functions, fake endpoints or “coming soon” charts with mock data.
8. **No optional features before all core features work.** Delayed-label upload, authentication, Docker, LLM explanations, scheduled jobs and extra models are stretch work only.
9. **Windows-first, free tools only.** Do not install paid services or anything that needs a credit card.
10. **A phase is finished only when its gate checklist is met**, tests pass, and you have recorded the real output.

## 3. Roadmap

| Phase | Weeks | Goal | Detailed guide | Main proof |
|---|---|---|---|---|
| 1 | 1–2 | Data and baseline models | `PHASE_1_DATA_AND_MODELS.md` | Artifacts load; tests pass; baseline report is reproducible |
| 2 | 3–4 | Monitoring engine | `PHASE_2_MONITORING_ENGINE.md` | Unit tests pass on synthetic drift, quality and performance cases |
| 3 | 5–6 | Experiments and alerts | `PHASE_3_EXPERIMENTS_AND_ALERTS.md` | Validation-tuned, frozen settings; real test results for all strategies and Evidently |
| 4 | 7–8 | API and dashboard | `PHASE_4_API_AND_DASHBOARD.md` | End-to-end upload → stored run → dashboard works and survives restart |
| 5 | 9–10 | Documentation and demo | `PHASE_5_DOCUMENTATION_AND_DEMO.md` | A stranger can reproduce the demo and results from the README |

At the end of every phase, report back to the mentor with:

1. The phase gate checklist with each item marked done or not done.
2. The **real** test command and output (paste it into the log and into the chat).
3. A short plain-language explanation in your own words of what the code does.
4. Answers to three viva questions from that phase’s guide.

Do not start the next phase until the mentor reviews the evidence. If something is too hard or a plan step is wrong, stop and say so instead of faking around it.

## 4. One-time setup (do this yourself in Phase 1)

Open PowerShell in the project folder:

```powershell
cd "C:\Users\adhin\OneDrive\Desktop\VS CODE\mini-project"
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

If PowerShell blocks activation, either allow it for this session only:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

or call the environment’s Python directly without activating:

```powershell
.\.venv\Scripts\python.exe -m pip --version
```

Confirm the interpreter is the virtual environment before installing:

```powershell
python -c "import sys; print(sys.executable)"
```

It must print a path inside the project’s `.venv`.

### Dependencies by phase

Pin versions you actually use. The versions below were observed on this machine; recheck with `python -m pip show <package>` if needed.

- **Phase 1:** `numpy==2.3.2`, `pandas==2.3.1`, `scipy==1.16.1`, `scikit-learn==1.7.1`, `joblib==1.5.1`, `pytest==9.0.3`.
- **Phase 2:** add `pydantic` (version 2.x; run `python -c "import pydantic; print(pydantic.__version__)"` after installing and pin it).
- **Phase 3:** add a pinned `evidently` version that installs and runs on Python 3.13. Check its compatibility before designing the adapter. Never leave it unpinned.
- **Phase 4:** add `fastapi`, `uvicorn[standard]`, `sqlalchemy`, `httpx`, `python-multipart`, and pin them.
- Frontend dependencies are installed with `npm` in `frontend/` in Phase 4.

At the end of each phase run `python -m pip freeze > requirements.txt` (or update `pyproject.toml`) so the environment is reproducible.

### First-time project files

You will create these as needed; do not create empty future modules. Start with:

```text
.gitignore
pyproject.toml
docs/... (already present)
ml_pipeline/          # Phase 1
monitoring/           # Phase 2
experiments/          # Phase 3
backend/              # Phase 4
frontend/             # Phase 4
tests/                # cross-module integration tests, later phases
```

Minimum `.gitignore`:

```gitignore
.venv/
__pycache__/
*.pyc
.pytest_cache/
.mypy_cache/
.ruff_cache/
.env
*.db
*.sqlite3
data/raw/
data/splits/
data/artifacts/
data/uploads/
node_modules/
frontend/.next/
frontend/out/
```

`data/**` is regenerated by scripts and documented in the README. Commit small experiment summary files from `experiments/results/`, not raw data.

Suggested `pyproject.toml` starting point (add dependencies as phases need them):

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "modelguard"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
  "numpy==2.3.2",
  "pandas==2.3.1",
  "scipy==1.16.1",
  "scikit-learn==1.7.1",
  "joblib==1.5.1",
]

[tool.setuptools.packages.find]
include = ["ml_pipeline*", "monitoring*", "experiments*", "backend*"]

[tool.pytest.ini_options]
testpaths = ["ml_pipeline/tests", "monitoring/tests", "experiments/tests", "backend/tests", "tests"]
markers = [
  "integration: uses generated artifacts or a real database",
]
```

Install the project in editable mode once packages exist:

```powershell
python -m pip install -e .
```

If package discovery complains before a package exists, create the package folder with `__init__.py` first or install the individual dependencies for now.

### Git and GitHub (required from day 1)

Follow `docs/START_HERE.md` and `docs/CONTRIBUTING.md`. Short version for the repo owner:

```powershell
git init
git branch -M main
git add .gitignore README.md AGENTS.md CLAUDE.md proposal.md pyproject.toml docs .github
git commit -m "docs: add approved plan, contracts, guides and agent rules"
git remote add origin <your-repo-url>
git push -u origin main
```

Only add paths that exist; never commit `.venv`, raw datasets, splits, artifacts, uploads, databases, `.env` or `node_modules`. After the first push, do **not** commit directly to `main` when working with others: create one branch per slice, update `docs/PROGRESS_LOG.md`, push, open a PR with the template, get review if applicable, and merge only when tests pass. Even as a solo builder, use branches and PRs for every slice and every phase gate. See `docs/CONTRIBUTING.md` for the exact workflow.

At the end of every session, your branch should be pushed with a PR open/updated, and `docs/PROGRESS_LOG.md` should contain the real commands, real output and next step.

## 5. How to run a work session

Use this loop for every slice. A slice should take 1–3 hours.

1. **Pick one slice** from the phase guide. Example: “clean and split Adult”.
2. **Write down the contract** it must satisfy, from `docs/CONTRACTS.md`. If the contract is unclear, ask the mentor before coding.
3. **Write the smallest failing test first** where practical (for example: “splits have no overlapping feature+target rows”).
4. **Implement just enough code** to make it pass. Use small pure functions; keep file I/O at the edges.
5. **Run the focused test**, then the whole current test suite. Fix failures before adding features.
6. **Run the real command** for that slice and inspect the output by opening the generated file.
7. **Paste the real output** into `docs/PROGRESS_LOG.md` and commit.
8. **Stop at a clean point.** Never leave the repo with failing tests overnight.

When you ask the mentor for help, include: the slice, the exact command you ran, the complete error or output, what you expected, what you tried, and the relevant file content. Do not paste only “it doesn’t work”.

### Testing expectations

- Unit tests use small synthetic data and must not need the internet.
- Integration tests may use real generated artifacts or a temporary SQLite database. Mark them with `@pytest.mark.integration` if they are slower or need generation first.
- Never make tests depend on exact model metric values. Assert structure, finite ranges, invariants and known synthetic results.
- Every bug fix gets a regression test.
- After Phase 4, also run the backend/frontend build checks listed in that phase.

### Coding expectations

- Python 3.11+ style: type hints on public functions, small modules, clear names, no notebook-only code.
- Use `pathlib.Path` for paths; never hard-code `C:\Users\...` in source.
- One random seed convention: global split/training seed `42`; tuning/final experiment seeds come from Phase 3 and are never reused for tuning.
- Do not catch every exception and return “OK”. Fail loudly in development; convert only expected user errors into clean API errors.
- No secrets in code. Local defaults are enough for this project.
- Keep the monitoring engine independent of FastAPI, SQLite and the frontend.

## 6. Exact folder target

```text
modelguard/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/                 # models, runs, alerts, dashboard, experiments, health
│   │   ├── core/                # settings, upload limits, error types
│   │   ├── db/                  # session, ORM tables, catalog seeding
│   │   ├── schemas/             # Pydantic request/response models
│   │   └── services/            # model_catalog, csv_intake, run_service, alerts
│   └── tests/
├── monitoring/
│   ├── contracts.py
│   ├── quality.py
│   ├── drift/                   # ks.py, chi_square.py, psi.py, combine.py
│   ├── prediction.py
│   ├── performance.py
│   ├── ranking.py
│   ├── reasons.py
│   ├── engine.py
│   └── tests/
├── ml_pipeline/
│   ├── data/                    # download, clean, split, schema checks
│   ├── train_classifier.py
│   ├── train_regressor.py
│   ├── importance.py
│   ├── evaluate.py
│   ├── train_all.py             # orchestrates both models + catalog
│   └── tests/
├── experiments/
│   ├── scenarios.py
│   ├── runner.py
│   ├── evaluate.py
│   ├── tune.py
│   ├── evidently_adapter.py
│   ├── configs/
│   ├── results/
│   └── tests/
├── frontend/
│   ├── app/
│   ├── components/
│   ├── lib/
│   ├── types/
│   ├── package.json
│   └── ...
├── data/                        # gitignored runtime data
│   ├── raw/
│   ├── splits/
│   ├── artifacts/
│   └── uploads/
├── docs/
├── tests/integration/
├── pyproject.toml
├── requirements.txt
├── README.md
└── .gitignore
```

## 7. Config and secrets

Use environment variables only when a value truly differs by machine. Local defaults:

- Backend database: `sqlite:///./data/modelguard.db` (relative to repo root; the app should resolve paths from a single settings module so tests can override them).
- Artifacts root: `data/artifacts`.
- Uploads root: `data/uploads`.
- Frontend API base: `http://localhost:8000` through `NEXT_PUBLIC_API_BASE_URL`.
- No authentication in the core local version. Bind to `127.0.0.1` and say clearly in the README that this is not an internet-facing deployment.

## 8. What “done” looks like for you

At the end you should be able to explain, without slides:

- Why each split exists and what data touched the model before deployment.
- How KS, chi-square and PSI differ, why p-values alone are not enough, and how effect size is computed.
- Why performance cannot be reported without labels, and how label validity is checked.
- How feature importance enters the alert score and why unimportant-feature drift is a stress test.
- How thresholds were tuned on validation without touching test, and what your real results were — including cases where the proposed method did not win.
- How an upload could attack the system and which controls stop each attack.

If you cannot explain a piece, return to that phase’s guide and tests before moving on.
