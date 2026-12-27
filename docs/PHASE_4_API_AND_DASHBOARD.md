# Phase 4 — API and Dashboard

**Weeks:** 7–8  
**Purpose:** turn the tested engine and artifacts into a local web platform: secure CSV intake, stored monitoring history, ranked alerts, and a clear dashboard. No new monitoring science in this phase; wire up what already works.

**Read first:** `CONTRACTS.md` Sections 2, 3, 6 and 7; Phase 2 engine notes; Phase 3 frozen config.

## Phase outcomes

1. SQLAlchemy models and SQLite database with seed data from the artifact catalog.
2. FastAPI application with all endpoints in `CONTRACTS.md`, Pydantic schemas and consistent error envelopes.
3. Secure CSV intake: size/row/column limits, strict parsing and validation before any engine work.
4. A run service that executes the engine once and stores every section plus ranked alerts atomically.
5. Next.js + TypeScript + Tailwind dashboard, with Recharts charts driven by real API data only.
6. Backend tests (unit + TestClient integration) and a frontend production build.
7. A demonstrated end-to-end flow and persisted history across a server restart.
8. Real API/command output pasted into the progress log.

Optional stretch items (only after the gate checklist passes): delayed-label upload endpoint, re-running a stored batch, filters/search on history. Do not start these before core is done.

## Suggested slices

| Slice | Output | Proof |
|---|---|---|
| 1. DB models and session | tables create; temp DB tests | SQLAlchemy tests; FK cascade |
| 2. Catalog and model endpoints | seed two models; list/register/get | pytest for `/api/models` |
| 3. CSV intake module | pure validator + storage helper | tests for all rejection cases and soft findings |
| 4. Monitoring run service | intake → engine → DB → RunDetail | integration test with a real batch |
| 5. Runs, alerts, dashboard endpoints | list/detail, PATCH alert, summary, experiments summary | endpoint tests |
| 6. Frontend foundation | Next.js app, shared types/API client, layout | `npm run build`, real overview loads |
| 7. Pages | Models, New Run, History/Run Detail, Alerts, Experiments, Overview | manual checklist against real backend |
| 8. End-to-end and hardening | start scripts, README section, error/empty/loading states | full flow + restart persistence |

## Slice 1 — Database layer

- Create `backend/app/db/{base.py,session.py,models.py}` and an engine factory that accepts a database URL so tests can use a temporary SQLite file. Do not use a single global session connected to the production DB in tests.
- Tables and columns exactly as in `CONTRACTS.md` Section 6. Use JSON text columns with serialisation helpers or SQLAlchemy’s JSON type on SQLite; tests must confirm JSON round-trips.
- Enable `PRAGMA foreign_keys=ON` for every SQLite connection (for example a SQLAlchemy `connect` event listener). Test that deleting a run cascades to child rows (if cascade is configured) or that FKs reject orphan inserts.
- Create tables with a small explicit `init_db()` step; do not rely on import side effects. Avoid Alembic in v1; note this limitation.
- Index foreign keys and `monitoring_runs.created_at`.
- Timestamps: store UTC; serialise with `Z` or `+00:00` consistently.

**Tests:** tables exist; unique constraints; cascade; a run with all child result types round-trips; session rollback leaves no partial run.

## Slice 2 — Model catalog and model endpoints

- `backend/app/services/model_catalog.py` reads `data/artifacts/catalog.json` and each bundle’s JSON files. It resolves bundle paths only from the catalog file and refuses paths escaping the artifacts root.
- `seed_models()` inserts one catalog row per catalog model if not present. On startup, if artifacts are missing, fail with a clear message telling the user to run Phase 1 commands; do not start with empty fake models.
- `POST /api/models` accepts only `{name, model_key, version}`. Validate `name` (stripped, 1–80 chars), look up `(model_key, version)` in the catalog, 404/422 if unknown. Store artifact/reference paths from the catalog, not from the request. Why allow multiple entries for one catalog key? User-friendly display names; artifact columns are copied. Decide whether duplicate names are allowed and test it (recommended: same `model_key/version` + same name → 409, or simply return existing; document).
- `GET /api/models` and `GET /api/models/{id}` return ModelCard/ModelDetail without filesystem paths.
- `python -m backend.app.db.seed` (or startup `init_db` + `seed_models`) should be idempotent: restarting does not duplicate models.

**Tests:** list after seeding has two models; register works for both catalog entries; unknown key/version → 404/422; request containing extra fields such as `artifact_path` is rejected (`extra="forbid"`) or ignored explicitly — test it; duplicate registration behaviour; response never contains `data/artifacts` or joblib paths; path-traversal attempts in `model_key` fail lookup.

## Slice 3 — CSV intake (security-critical)

Write a pure-ish `csv_intake` module and test it without FastAPI first. It should:

1. Given a `model_id` and upload, check model exists and `batch_name` is valid.
2. Read upload bytes with a hard cap: never read more than `MAX_BYTES + 1` into memory. If more → `CsvTooLargeError` → 413.
3. Decode as UTF-8 (`utf-8-sig` to allow BOM), reject NUL bytes or undecodable input → 422.
4. Parse strictly with Python’s `csv` module or pandas `read_csv` configured so malformed/unclosed quotes are errors. Validate header: non-empty, no blank header cells, no duplicate header names (after stripping), column count ≤ 100. Check extension/content type? Do not rely on it for security; accept CSV content regardless of the browser’s MIME type, but reject obviously binary content at decode/parse.
5. Check row count: 1 to 20,000 data rows; empty files/header-only → 422. Do not silently skip bad lines (`error_bad_lines`-style behaviour is forbidden); reject them.
6. Keep every cell as text or missing; do not let pandas coerce types. Return a DataFrame with string/NaN values, original filename (display only), column names and row count.
7. On success only, write the accepted CSV to `data/uploads/<uuid>.csv` via a server-generated filename; never derive a path from the upload. Ensure the uploads directory is outside any static route.
8. On any rejection, write nothing persistable; clean up temporary data.

Endpoint contract nuances:

- Structural errors (oversized, undecodable, malformed, duplicate/blank headers, too many rows/columns, empty) → 413/422 with error envelope.
- Semantically bad feature data (missing required feature columns, bad numbers, unexpected columns, invalid target values) is **not** rejected at intake. It creates a stored run with quality alerts and, where applicable, `prediction_drift: null` and `performance: null`. This is central to a monitoring product.

**Tests (parametrised):** exact size limit boundary (`==5 MB` accepted if valid CSV, `+1 byte` rejected); 20,000 rows accepted / 20,001 rejected; 100 cols accepted / 101 rejected; UTF-8 BOM accepted; non-UTF-8 bytes rejected; unclosed quote rejected; duplicate header after whitespace strip rejected; blank header rejected; empty/header-only rejected; filename `../../evil.csv` stored under UUID inside uploads and original filename only in DB; missing required column accepted at intake and left to engine quality; oversized request body does not hang or exhaust memory in tests.

Note: very large fields or a 5 MB single-line file must still be bounded by the same byte cap; parser behaviour on them should fail cleanly.

## Slice 4 — Monitoring run service

Create `run_service.py` (or similar). Flow:

1. Validate request, load `models` row, read catalog artifacts for its `(model_key, version)` (trusted only), resolve `schema.json`, `reference.csv`, `feature_importance.json`, `baseline_metrics.json`.
2. Load trusted model with joblib through the catalog loader. Never load anything from `data/uploads` as a model.
3. Call CSV intake → DataFrame.
4. Choose the ranking config: use the frozen Phase 3 config (copy it into `monitoring/configs/` or load from a known repo path). Record its version/hash in `monitoring_runs.thresholds_json`. Do not tune live.
5. Call the monitoring engine with schema, reference, model, baseline metrics, importance and config.
6. Persist in **one transaction**: run row (status `completed`, overall score/severity, labels_available from engine outcome, thresholds JSON), all quality checks, drift rows, prediction rows, performance rows, ranked alerts. On unexpected exception: roll back; return a clean 500 envelope; log server-side details; optionally store a failed run without partial children only if you can do so atomically and safely (optional).
7. Stored upload path is the UUID file; keep it for potential future delayed labels (stretch) but never serve it.
8. Build RunDetail from stored rows, not by re-running the engine on GET.

Batch name: stripped, 1–100 chars; do not allow HTML/script tags to be rendered raw in the frontend (React escapes by default; still validate length and reject control characters). `labels_available` must come from whether performance/labels were valid; assert consistency in tests.

**Tests (TestClient with temp DB and real artifacts):**

- Valid unlabeled Adult batch → 201, run and child rows persisted, `performance` null, at least the expected sections present; reloading GET returns identical JSON to POST (except nothing time-dependent that differs).
- Valid labeled batch → `performance` non-null with metric rows; baseline values match artifact JSON.
- Batch missing a required feature column → 201 stored run, critical quality alert, `prediction_drift` null, `performance` null, other features have drift rows.
- Batch with 20% missing values → 201, quality alerts persisted and ranked.
- Invalid structural CSV → 4xx, no run/rows persisted, no orphan upload file left behind.
- Engine exception (monkeypatch) → 500 envelope, transaction rolled back (no run row).
- Two concurrent/sequential uploads get distinct run IDs and child rows.

## Slice 5 — Remaining endpoints

- `GET /api/monitoring-runs`: filters `model_id`, pagination `limit` (1–100, default 20), `offset` ≥ 0; newest first; `total` is filtered count; include `alerts_count`; only summaries (not full checks).
- `GET /api/monitoring-runs/{id}`: full nested RunDetail reconstructed from stored tables; 404 if absent.
- `GET /api/alerts`: filters `model_id`, `status`; join to runs for filtering/order; sort newest run first then `rank`; pagination optional but consistent; include total.
- `PATCH /api/alerts/{id}`: Pydantic body with enum status; allow only transitions in the contract; update `updated_at`; 409 for invalid transition; 404 unknown. Test all valid/invalid transitions.
- `GET /api/dashboard/summary`: counts and lists filtered by `model_id` if given; open alerts counts by severity over open alerts only; latest runs (e.g., 5); top open alerts sorted by newest/highest score (document rule); 404 for unknown model filter or empty summary? Choose: unknown model_id → 404; no data → zero/empty fields, not fake rows.
- `GET /api/experiments/summary`: read the generated Phase 3 `experiments/results/summary.json` (allow a configured path for tests); if missing or unreadable → 404/503 with clear error, no made-up data. Never let query parameters choose arbitrary file paths.
- `GET /api/health`.
- Configure CORS for `http://localhost:3000` only in local development; no wildcard with credentials. No auth in v1; README states local-only.

**Error handling:** register exception handlers so custom intake errors and validation errors return the contract envelope where practical. Unexpected exceptions return a generic 500 envelope; log the traceback server-side. Do not include file paths or stack traces in responses.

## Slice 6 — Frontend foundation

Use Next.js (App Router) + TypeScript + Tailwind CSS in `frontend/`. Suggested setup (use the current stable versions and commit the lockfile):

```powershell
npx create-next-app@latest frontend --typescript --tailwind --eslint --app --src-dir=false --import-alias "@/*"
cd frontend
npm install recharts
```

If the interactive installer differs, accept App Router, TypeScript, Tailwind and ESLint; keep the structure simple. Do not enable paid services, telemetry-dependent features or cloud deployment.

Frontend pieces:

- `lib/api.ts`: typed fetch helpers with `NEXT_PUBLIC_API_BASE_URL` default `http://localhost:8000`; handle error envelopes, network failure and loading states; no `any` everywhere.
- `types/`: TypeScript interfaces mirroring the API contract (models, run detail/summary, alerts, dashboard summary, experiments summary). Keep them hand-written and small; no code generation needed.
- `components/layout`: sidebar/top nav linking Overview, Models, New Run, History, Alerts, Experiments. Clean, responsive, readable typography. No giant marketing hero; this is a monitoring tool.
- A small shared `SeverityBadge`, `MetricCard`, `EmptyState`, `ErrorState`, `LoadingState`.
- Global banner/note where appropriate: **“Drift is a signal to investigate, not proof of model failure. Performance is shown only when true labels are provided.”**
- Build must pass with no TypeScript errors (`npm run build`), and pages must not crash when API is down or returns empty data. Empty state text should explain what to do, not show zeros that look like real metrics.

## Slice 7 — Pages and real data mapping

Build pages one at a time, each against the running backend. No mock data in committed code; local fixtures only inside tests if needed.

1. **Overview** (`/`): counts from `/api/dashboard/summary`; latest runs table with severity; top open alerts; model selector if multiple. Each row links to run detail/alerts. Show real empty state before any runs.
2. **Models** (`/models`): model cards/table (name, dataset, task, version, baseline metrics) and register form (select catalog keys `adult_logreg/v1`, `housing_rf/v1` instead of free-text key if possible; name input). After registering, navigate/show success.
3. **New Run** (`/runs/new`): select registered model, batch name, CSV file input, explain required feature columns and optional `target`; display API validation errors clearly; on success go to run detail. Include a short “CSV rules: ≤5 MB, ≤20,000 rows, features in header; target optional” note. File input only; no model upload UI.
4. **Run Detail** (`/runs/[id]`): overall severity/score banner; labels-available message; data quality checks table (failed first, expandable details); drift table per feature with KS/chi-square, p-value, effect size, PSI, drift flag; prediction drift summary and tests (or why unavailable); performance section with baseline vs current and degraded flags (or “True labels were not provided, so measured performance is unavailable”); alerts list with reason text and evidence; link to labels docs. Make the p-value/effect-size distinction visible: show both; note effect-size gating in a tooltip or helper text.
5. **History** (`/runs`): paginated table of runs with model filter; rows link to detail. Could be combined with Overview but keep a dedicated history list.
6. **Alerts** (`/alerts`): filters by model/status; ranked cards/table: severity, score, feature, alert type, reason, run link/time, status; acknowledge/resolve buttons calling PATCH and updating UI. Show resolved history. Empty state when no alerts.
7. **Experiments** (`/experiments`): reads `/api/experiments/summary`; renders the scope notes, main label-free and label-aware comparison tables, strategy metrics, delay summary, scenario metadata and `key_result`. If files are missing, clear error/empty state. Do not duplicate or edit numbers in frontend code. Static figures from `docs/` stay in the report/README; the dashboard page does not need to display images.

Charts (Recharts) — use only when there is data:

- Run history trend for a selected model: overall score and/or alert count over time; two separate small charts are clearer than one overloaded axis.
- Maybe feature drift strength bars for the selected run (top features) and baseline vs current performance bars. Choose 2–3 high-value charts, no chart wall. Trend charts need enough runs; with fewer, show the table/empty state. Ensure axes, units and legends are labelled with real metric names.
- No fake sparkline data, no hard-coded trend arrays, no random placeholders.

Accessibility/UX basics: semantic headings, buttons with labels, form labels, colour not the only severity cue (text badge), tables scroll on small screens, loading/error states, consistent date formatting.

## Slice 8 — End-to-end verification and local run

Write clear run instructions (root README section) to start both apps from two terminals:

```powershell
# Terminal 1 (project root, venv active)
uvicorn backend.app.main:app --reload --host 127.0.0.1 --port 8000

# Terminal 2
cd frontend
npm run dev
```

(Adjust module path if your backend package layout differs; document the exact working command.)

Manual end-to-end checklist on the real app — record actual observations/screenshots:

- [ ] Fresh DB + seed creates both models, Overview shows real zero/empty states.
- [ ] Register a named model from the catalog; it appears in Models and selectors.
- [ ] Upload normal adult test batch without labels → Run Detail shows quality, drift, prediction drift; performance says unavailable; history updated.
- [ ] Upload labeled normal batch → measured performance appears with baseline/current.
- [ ] Upload a batch missing a required column → stored run, critical missing-column alert, prediction/performance unavailable, no crash.
- [ ] Upload a batch with injected missing values or drift → alert appears with plain-language reason; top alert ordering visible on Alerts page.
- [ ] Upload a batch with an unexpected column and bad numeric token → quality flags visible.
- [ ] Upload invalid CSV (oversized or duplicate header) → friendly error, no run created.
- [ ] Acknowledge then resolve an alert; state persists after page reload and backend restart.
- [ ] Restart backend → history, alerts and models still present (SQLite persistence).
- [ ] Experiments page shows real Phase 3 results or a clear missing-results state.
- [ ] `npm run build` succeeds; backend tests pass.

Use test batches generated from real splits in a script or notebook-free helper; do not hand-edit result JSON.

## Backend tests to have by the end

- Unit tests for intake, error mapping, catalog path safety, alert transition rules.
- API tests for every endpoint (happy path + 404/validation/409 cases) with a temp SQLite DB and real artifacts or well-marked integration setup.
- A test that a request containing an uploaded executable/joblib-like file or path field cannot cause any model load; no such route exists.
- A test that `/api/experiments/summary` rejects path traversal attempts and missing files cleanly.
- Test that failed transactions leave no orphan `monitoring_runs` row or child rows.

Run:

```powershell
pytest backend/tests -q
cd frontend; npm run build
```

Paste the real summaries into the progress log.

## Phase 4 gate checklist

- [ ] All seven DB tables exist per contract and persist real data across restart.
- [ ] Every endpoint in `CONTRACTS.md` works; errors use the agreed envelope.
- [ ] No endpoint accepts a model file, artifact path or reference path from the client.
- [ ] CSV limits enforced server-side by byte count; structural vs soft findings handled correctly.
- [ ] Runs and children stored atomically; GET reads from DB, not re-running the engine.
- [ ] Alert transitions enforced and persisted.
- [ ] Dashboard pages show only real API data with loading/empty/error states and the drift-is-not-failure note.
- [ ] End-to-end checklist completed and observed by you.
- [ ] `pytest backend/tests -q` passes; `npm run build` passes.
- [ ] Real outputs pasted into the progress log; README run steps verified from a clean terminal.

## Viva questions for the Phase 4 review

Prepare all six; three will be asked.

1. Walk through an upload from HTTP request to stored alerts. Where exactly is the model loaded from, and why can a user not replace it with their own joblib file?
2. Why is a CSV with a missing required feature column stored as a completed run with critical alerts instead of returning 422? What would a user lose if you rejected it?
3. You read the upload with a 5 MB cap. Why is checking `Content-Length` alone insufficient, and why is parsing with pandas/sklearn defaults without text mode risky for validation?
4. How does your transaction boundary prevent a failed monitoring run from leaving half-written results? How did you test that?
5. On Run Detail a batch has zero drift alerts but `performance` is `null`. What should the UI say, and why must it not show the baseline F1 as the current F1?
6. Which security control stops path traversal through the uploaded filename, and which stops a client from choosing an arbitrary artifact bundle? Point to the code and the test for each.

## Reporting back

Send the Phase 1-style report with real test/build output, the end-to-end checklist observations, and screenshots or paths to them. Stop and wait for review before Phase 5.
