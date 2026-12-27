# Start Here — Onboarding for Everyone Working on ModelGuard

**Who this is for:** the student owner, any human collaborator or reviewer, and anyone using an AI assistant on this repo. **AI agents:** your binding rules are in `AGENTS.md`; this page tells the human what to expect and what to do.

**The one rule behind everything here:**

> Read → plan → write the code yourself → run tests → record real output in `docs/PROGRESS_LOG.md` → push a small branch → get review → pass the phase gate.

Work that is not committed, logged or explainable in your own words does not count as finished. The goal is an internship-ready project you can defend, not a repo an AI built for you.

> **Current repo status:** planning and documentation only. No application code, models or results exist yet. The first phase is Phase 1. If you are a new teammate joining later, start from the latest `docs/PROGRESS_LOG.md` and `main` branch instead.

## 1. First 60 minutes: read in this order

Do this once before writing any code. Keep the docs open in a second tab while you work.

| # | Read | Time | Depth | Why |
|---|---|---|---|---|
| 1 | `README.md` | 3 min | Skim | What ModelGuard is and whether the code exists yet |
| 2 | `AGENTS.md` | 7 min | Read fully | If you use any AI assistant, this controls how it must behave |
| 3 | `docs/START_HERE.md` (this page) | 10 min | Read fully | Your onboarding, session routine and logging rules |
| 4 | `docs/BUILD_GUIDE.md` Sections 1–5, 7–8 | 15 min | Read carefully | Rules, setup, roadmap, folder target, definition of done |
| 5 | `docs/BUILD_GUIDE.md` Section 6 | 5 min | Skim | Folder target; revisit when creating each module |
| 6 | `docs/CONTRACTS.md` | 20 min | Skim now, reference daily | Fixed formats; do not memorise, just know where each rule lives |
| 7 | Your current phase file (today: `docs/PHASE_1_DATA_AND_MODELS.md`) | 20 min | Read the whole file once, then deeply only the current slice | You need the destination and the gate, not every implementation detail on day one |
| 8 | `docs/PROGRESS_LOG.md` | 5 min | Skim | Shows what is done, what is pending and who owns what |
| 9 | `docs/CONTRIBUTING.md` | 10 min | Read before your first commit/push | Branches, PRs, review and how the progress log is updated on GitHub |

**Do not read all five phase files on day one.** It is normal to feel overwhelmed. Read Phase 1 now; read Phase 2 only when Phase 1 is signed off. The phase guides contain viva questions and checklists you will return to at gates.

**Reading check:** after reading, you should be able to answer these five questions. If not, re-read the linked section or ask the mentor.

1. What are the four data splits and what is each used for? (`BUILD_GUIDE.md` §2, `CONTRACTS.md` §1)
2. Why can’t you show accuracy/F1 when a batch has no true labels? (`CONTRACTS.md` §3)
3. What must every PR update, and what must never be committed? (`CONTRIBUTING.md`)
4. What does Mentor Mode forbid an AI agent from doing by default? (`AGENTS.md` §2)
5. What are the first two slices of Phase 1? (`PHASE_1_DATA_AND_MODELS.md`)

## 2. One-time onboarding checklist

Tick these once per person/machine. If you get stuck on any item, use the help format in Section 8 instead of guessing silently.

- [ ] I have read the files in Section 1 (or scheduled the remaining reading before coding).
- [ ] I have notes of any questions/confusions to ask the mentor before coding.
- [ ] Git is installed and this repo is cloned (or initialised and pushed to GitHub if you are the owner). `git status` works.
- [ ] I have set `git config user.name` and `git config user.email` (use your GitHub email/username).
- [ ] I have read `docs/CONTRIBUTING.md` and know the branch, commit and PR rules.
- [ ] I know which phase/slice is currently open from `docs/PROGRESS_LOG.md`.
- [ ] The previous phase gate is signed off before I start a new phase (Phase 1 needs no earlier gate).
- [ ] I have set up Python/Node as needed for this phase (`BUILD_GUIDE.md` §4) and confirmed the virtual environment path.
- [ ] If I am using an AI assistant, I know to start with the Mentor Mode prompt in Section 6 and to stop it if it writes code for me.
- [ ] If I am joining a team, I have claimed one open slice/issue and told the others, so nobody duplicates work.
- [ ] I know what must never be committed: `.venv/`, `data/raw/`, `data/splits/`, `data/artifacts/`, `data/uploads/`, databases, `.env`, secrets, `node_modules/`, `frontend/.next/`.

**Owner only (once for the repo):** create the GitHub repository, add the remote, make sure `.gitignore` exists before the first commit, and push `main`. Follow `CONTRIBUTING.md` §2. Do not commit generated data or virtual environments just to “get everything on GitHub”.

## 3. Every work session: start and finish checklists

A “session” is one small slice or a clearly defined part of it, usually 1–3 hours. Log each session; do not batch a week of work into one vague entry.

### Start of session (5 minutes)

- [ ] Pull the latest `main`: `git switch main` then `git pull --ff-only`.
- [ ] Open `docs/PROGRESS_LOG.md` and check the last completed slice and any open blocker.
- [ ] Confirm you are allowed to work on this phase: the previous phase gate is signed off.
- [ ] Create or switch to a branch for this slice (for example `git switch -c phase-1/adult-split`). Team members: use your initials if names collide, e.g. `phase-1/ab/adult-split`.
- [ ] Add a new dated entry at the **bottom of the current phase section** in `docs/PROGRESS_LOG.md` with your goal, owner and “In progress” status. Do not edit earlier entries.
- [ ] Read only the guide section and contract sections for today’s slice. Skim the slice’s tests/acceptance criteria before coding.
- [ ] If using AI, start it with the Mentor Mode prompt in Section 6.

### During the session

- [ ] Write the smallest failing test first where practical; watch it fail for the right reason.
- [ ] Write the smallest implementation that makes it pass. Small steps, frequent test runs.
- [ ] Run the real command for the slice and open the generated files to inspect them. Do not assume they are correct.
- [ ] Record commands, key real outputs, failures and decisions in your log entry as you go, not from memory later.
- [ ] If stuck for more than 20–30 minutes, stop and prepare a help request (Section 8). Log the blocker.

### End of session (10 minutes)

- [ ] Focused test passes, then the full current phase test suite passes. If something is still failing, do not merge it to `main`; keep it on a draft branch/PR and record the failure and next step.
- [ ] Run the slice’s real command and save the key output in the log.
- [ ] Finish the log entry: commands, real output, files changed, decisions/deviations, problems and next slice. Mark it complete or “WIP — blocked on …”.
- [ ] Update the current phase checklist (`- [ ]` → `- [x]`) only for items that are truly evidenced.
- [ ] Run `git status`; confirm no ignored data/secrets are staged.
- [ ] Commit code + tests + docs/progress log together with a clear message (see `CONTRIBUTING.md`).
- [ ] Push the branch and open/update a pull request using the PR template, even if it is a draft.
- [ ] If this was the last slice of the phase, do **not** start the next phase. Complete the phase gate report and request review (Section 5).

### End-of-session definition of done

A session is done only when all of these are true:

- the slice’s acceptance criteria/test are satisfied and the real output is logged;
- `git status` is clean (everything intended is committed and pushed; nothing forbidden is tracked);
- your branch is pushed and a PR exists or is updated;
- the log entry explains what you did, in words you can defend;
- you can state the next slice or the exact blocker.

## 4. Progress tracking with `docs/PROGRESS_LOG.md`

We use **one shared progress log** in every branch and PR. It is the project’s evidence trail and the first thing a reviewer or mentor reads.

### Rules everyone must follow

1. **The person who did the work writes the entry.** A reviewer or mentor does not write your entry. An AI agent never fills in results for you.
2. **Append, do not rewrite.** Add new entries at the bottom of the current phase section. Never edit, delete or “tidy” an older entry. If a previous statement was wrong, add a new dated correction.
3. **Use real output only.** Copy actual command lines, actual pytest summaries and actual error messages. Never type plausible numbers. For very long output, paste the key lines and a path to the full output file; do not paste a fabricated summary.
4. **Include failures and dead ends that mattered.** They show real engineering and help reviewers. Resolve them in a later entry or the same entry with a dated “Resolved” note.
5. **One entry per session.** Include owner/initials so a multi-person log is readable. When a phase has several contributors, entries are ordered by date; if two are on the same day, add initials and approximate time.
6. **No secrets or personal data.** Do not paste API keys, tokens, private paths containing sensitive usernames, or private data.
7. **Every work PR updates the log.** A PR that changes code, tests, configs, docs or experiment results must add a log entry. Trivial typo fixes may say “no log entry needed — typo only” in the PR description.
8. **Update checklists honestly.** Leave a box unchecked if the evidence is missing. An unchecked box is information; a falsely ticked box is dishonesty.
9. **Gate reports are separate.** Finish the gate report only when all phase work is done. Only the reviewer/mentor fills the review outcome/sign-off line; if you are solo, paste their written sign-off there rather than writing it yourself.
10. **Commit the log with the work it describes.** Do not leave the log update in a separate later PR unless the PR description explains why.

### Entry template (copy this under the current phase)

````markdown
### YYYY-MM-DD — Phase N, Slice name (Owner: your name/initials)

- Status: complete | in progress | blocked
- Goal for this session:
- Commands run:
- Real output (key lines, including pytest summary):

```text
paste real output here
```

- Files created/changed:
- Decisions / deviations from the guide (with reason):
- Problems hit / blockers (and how resolved or what you tried):
- Learning check: which part can you now explain without notes? What is still unclear?
- Next slice:
````

### Multi-person and conflict rules

- **Claim before you code.** For a team, open/claim a GitHub Issue for the slice (or comment “claimed” if issues are not used yet) and add your name to the log entry. Do not work on an already-claimed slice.
- **Avoid conflicts:** update the log at the end of your session, commit and push promptly; do not let a branch sit for days with only a log edit.
- **Conflict?** Rebase/merge `main` into your branch, keep **both** entries chronologically (yours after the existing ones unless your dates say otherwise), never delete another person’s entry. Then re-run tests if code overlapped.
- **Reviewers do not silently fix your log.** They comment on the PR or add a review note; you make the change.

### Phase gate report

At the end of a phase, replace/complete the phase’s gate section in `PROGRESS_LOG.md`:

- paste the full checklist with honest checkmarks;
- paste real test/build output;
- link real report files and artifacts paths;
- write the plain-language explanation in your own words;
- record your answers to the three viva questions;
- leave the review/sign-off line for the reviewer/mentor.

Open a PR for the gate report (see `CONTRIBUTING.md` §6). **Do not create branches or commits for the next phase until that PR is merged with a recorded sign-off.**

## 5. GitHub workflow in 30 seconds

Full rules, commands and PR checklist: `docs/CONTRIBUTING.md` and `.github/pull_request_template.md`.

1. Sync `main` and create a branch for one slice: `phase-1/adult-split` (team: include initials).
2. Work in small commits, running tests as you go. Update the progress log.
3. Push the branch: `git push -u origin <branch-name>`.
4. Open a pull request on GitHub (draft is fine while WIP). Fill in every section of the template, including real test evidence, learning check and log path.
5. Solo: self-review the diff against the checklist, wait for automated checks if any, then merge. Team: ask one other contributor to review; address comments before merging. Phase-end PRs need mentor/owner sign-off recorded in the progress log.
6. Delete the branch after merge. Never push directly to `main` when more than one person is working; never force-push `main`.

Anyone reviewing a PR should ask at least one “why” question. “Tests pass” is not the only bar; the author must be able to explain the change.

## 6. Using an AI assistant safely (Mentor Mode)

All AI tools in this repo follow `AGENTS.md`: they guide, question, review and hint. They do **not** write application code, tests or configs, run builds for you, or commit/push by default. Use this opening message (replace phase/slice):

```text
You are my ModelGuard mentor. Read AGENTS.md, README.md, docs/START_HERE.md,
docs/BUILD_GUIDE.md, docs/CONTRACTS.md, docs/PHASE_1_DATA_AND_MODELS.md and
docs/PROGRESS_LOG.md. I am on Phase 1, Slice 1 (Environment and skeleton).
Follow Mentor Mode: explain, ask questions, review my code and real output,
and give hints one step at a time. Do not write code, tests, configs or
reports for me, and do not run builds/training for me. Start by checking my
understanding of the slice goal and asking for my plan.
```

Good use of AI in this project:

- “Explain why PSI bins must be frozen from the reference data; don’t write the code.”
- “Here is my failing test and traceback; ask me questions to find the bug.”
- “Review this function against `CONTRACTS.md` §4 and tell me what’s missing.”
- “Ask me three viva questions on Phase 1.”

Not allowed unless you use the explicit override in `AGENTS.md` §6 and confirm it:

- “Write the whole monitoring engine.”
- “Just fix it, I don’t have time.”
- Pasting AI-generated code you cannot explain, or letting an agent commit/push for you.

If an override is used, record it honestly in the log entry under Decisions: what task the AI implemented, what you reviewed, what tests you ran and how you verified it. If you use an AI tool that ignores `AGENTS.md`, stop and start a fresh session with the prompt above.

## 7. Your first week (starting from the current empty repo)

The detailed steps are in `docs/PHASE_1_DATA_AND_MODELS.md`; this is just the rhythm.

| Session | Focus | Evidence before you push |
|---|---|---|
| 1 | Finish Section 1 reading; set up `.venv`, `.gitignore`, `pyproject.toml`; initial git commit; push `main` to GitHub | Environment path inside `.venv`; first commit/push of docs+skeleton (no data/venv) |
| 2 | Phase 1, Slice 2–3: download/inspect Adult and California Housing into `data/raw/`; record real counts, missing values, duplicates | Raw source notes; inspection output pasted in log; raw data not committed |
| 3 | Phase 1, Slice 4: clean + split; write split tests | Real split table; `pytest` output; test proves no overlap and deterministic splits |
| 4 | Phase 1, Slice 5–6: metrics module + Adult baseline; validation candidate table; artifacts | Hand-checked metric tests; real candidate scores; artifact files generated; log + PR |
| 5 | Phase 1, Slice 7–9: Housing baseline, permutation importance, catalog, report | Artifact tests pass; report numbers match JSON; gate checklist complete |
| Gate | Phase 1 gate PR | Real pytest output, report, viva answers, mentor review recorded — then wait before Phase 2 |

Your pace may differ. What matters is that every session ends with a pushed branch/PR and a real log entry. Never trade tests or evidence for speed.

## 8. When you are stuck

Use the **20-minute rule**: try for 20–30 minutes using docs, errors and focused experiments. If still stuck, stop and ask for help with this format:

```text
Phase/slice:
Goal:
What I tried (commands or steps):
Exact command that failed:
Full error/traceback (or the key lines + file path):
What I expected to happen:
What I think might be wrong:
Relevant files/snippets (just the relevant function, not the whole repo):
```

For AI mentors, paste that same block. For human teammates, open a draft PR or comment on the issue. Log the blocker in `PROGRESS_LOG.md` if it stops the session. Do not solve a block by pasting in code you do not understand or by weakening a test.

## 9. Who does what

| Role | Must do |
|---|---|
| **Work owner (student/contributor)** | Writes code, tests and docs; runs commands; pastes real outputs into the log; opens and updates PRs; answers reviewer questions; never commits forbidden files or unverifiable results |
| **Reviewer (teammate/peer)** | Checks PR against the contract and phase checklist; asks for real evidence; asks at least one “why” question; records review on GitHub; does not rewrite the author’s work |
| **Mentor** | Checks phase gate evidence; asks three viva questions; signs off or sends back concrete gaps; never fakes sign-off |
| **AI assistant** | Follows `AGENTS.md`: teaches, reviews and hints; does not write code, run builds, commit or push by default |
| **Repo owner (you, for now)** | Keeps `main` working, protects the shared log, adds collaborators with write access only when needed, and ensures no secrets/data are committed |

In the current solo setup you wear several hats. Keep the evidence standards for all of them; the phase gates and viva questions are where the mentor checks your work.

## 10. Quick links

- Rules and phases: `docs/BUILD_GUIDE.md`
- Contracts: `docs/CONTRACTS.md`
- Current phase: `docs/PHASE_1_DATA_AND_MODELS.md`
- Progress log: `docs/PROGRESS_LOG.md`
- Git/PR workflow: `docs/CONTRIBUTING.md`
- AI agent policy: `AGENTS.md`
- PR checklist template: `.github/pull_request_template.md`
