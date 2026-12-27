# Contributing to ModelGuard

**For humans:** the student owner, future teammates and reviewers. **For AI agents:** `AGENTS.md` is binding; agents guide and review but do not write application code, commit or push by default. This file explains the Git/GitHub workflow every human follows so `main` stays working, progress is visible and learning is protected.

This workflow applies whether you are building solo or with a team. Solo builders should still use branches and pull requests: it practises the workflow employers expect, and it keeps every slice reviewable.

## 1. Ground rules

- Follow the reading and session routine in `docs/START_HERE.md`.
- One slice per branch and PR. Keep PRs small enough to review in 15–20 minutes.
- Follow `docs/CONTRACTS.md` and the current phase guide. If a contract is wrong, change the doc first in its own PR/discussion; do not silently diverge in code.
- Never commit generated data, model artifacts, virtual environments, databases, secrets or code you cannot explain.
- Never merge with failing tests. `main` must stay runnable.
- Every work PR updates `docs/PROGRESS_LOG.md` with real evidence.
- Learning comes first: the PR author must be able to explain every line they added, including any AI-assisted part.

## 2. One-time GitHub setup

### If you are the repo owner and the project is not on GitHub yet

1. Create an empty repository on GitHub (for example `modelguard`). Do not let GitHub add its own README if this folder already has one.
2. In the project root, make sure `.gitignore` exists (minimum contents are in `BUILD_GUIDE.md` §4).
3. Initialise and push **only tracked project files**, never data or `.venv`:

```powershell
git init
git branch -M main
git add .gitignore README.md AGENTS.md CLAUDE.md proposal.md pyproject.toml docs .github
git commit -m "docs: add approved plan, contracts and solo build guide"
git remote add origin <your-repo-url>
git push -u origin main
```

Check `git status` and `git ls-files` before committing. If `.gitignore` did not exist when you first added files, do not commit `.venv/` or `data/`; remove them from the index with `git rm -r --cached .venv data` (your local files stay) and commit again. Only add paths that exist.

### If you are joining an existing repo

```powershell
git clone <your-repo-url>
cd modelguard
git config user.name "Your Name"
git config user.email "your-github-email@example.com"
git switch main
git pull --ff-only
```

Set `user.name`/`user.email` globally if you prefer (`git config --global ...`). Use your own GitHub-linked email if you want commits attributed to your profile. Never share GitHub passwords or personal access tokens in the repo or chat.

### Collaboration permissions

- For a small team, add contributors with write access and protect `main` if the repository is public: require pull requests and at least one approval before merging.
- If you are not added as a collaborator, fork the repo, push to your fork and open a PR from there.
- Never commit directly to `main` when more than one person works on the repo.

## 3. Branches

Create a branch from the latest `main` for every slice:

```powershell
git switch main
git pull --ff-only
git switch -c phase-1/adult-split
```

Naming convention:

```text
<phase>-<slice-short-name>              # solo
<phase>-<initials>/<slice-short-name>   # team, to avoid collisions
```

Examples: `phase-1/adult-split`, `phase-2/ab-quality-checks`, `phase-3/ps-evidently-adapter`, `fix/psi-zero-bins`.

Rules:

- One slice per branch; do not mix Phase 2 code into a Phase 1 branch.
- Rebase or merge `main` into your branch regularly if the branch lives for several days.
- Never force-push `main` or a shared branch; if you must force-push your own PR branch after review, use `--force-with-lease` and tell the reviewer.
- Delete the branch after merging.
- Do not start a branch for the next phase until the previous phase gate PR is merged with sign-off.

## 4. Commits

Write small commits that each do one logical thing. A useful message format is:

```text
<type>(<scope>): <short present-tense description>
```

Common types: `feat`, `test`, `fix`, `docs`, `refactor`, `chore`, `exp`.

Examples:

```text
test(split): assert no feature+target row overlaps across splits
feat(split): add deterministic four-way Adult split
docs(progress): log phase 1 slice 4 test output and duplicate counts
fix(psi): normalise zero-proportion bins before computing PSI
```

Rules:

- Commit code, tests and the matching `PROGRESS_LOG.md` entry together.
- Do not write vague messages like “final”, “stuff”, “update”, “fixes”.
- Do not commit with failing tests to a shared branch. If you need to save work in progress, push a draft PR and state clearly in the log/PR what is failing and why.
- Never rewrite history on `main`; never commit secrets. If a secret is accidentally committed, treat it as leaked, revoke/rotate it immediately and tell the owner/mentor. Removing it in a later commit is not enough.
- Always run `git status` before committing and `git diff --cached --stat` to see what is staged.

### Never commit

```text
.venv/  __pycache__/  *.pyc  .pytest_cache/  .env
data/raw/  data/splits/  data/artifacts/  data/uploads/  data/demo/
*.db  *.sqlite3  node_modules/  frontend/.next/  frontend/out/
```

Small generated result files from `experiments/results/` are allowed when the phase guide says so; raw data, artifacts and uploads are not.

## 5. Progress log updates (required)

`docs/PROGRESS_LOG.md` is the shared evidence trail. The exact entry template and rules are in `docs/START_HERE.md` §4; the short version:

1. Add a new dated entry at the **bottom of the current phase section** before you start work (goal, owner, in-progress). Finish filling it at the end of the session.
2. Include owner/initials in the heading when more than one person works on the repo: `### 2026-01-15 — Phase 1, Slice 4 (Owner: AB)`. Add `Status: complete | in progress | blocked`.
3. Paste **real** commands and key output (including failing output that matters). Never invent or “clean up” numbers.
4. Record decisions, deviations from the guide, problems and next slice. Paste paths for long outputs instead of hundreds of lines.
5. Never edit or delete someone else’s old entry. Corrections go in a new dated note.
6. Update checklists only for evidence you actually have.
7. Complete the gate report at the end of a phase and open a gate PR (Section 6). Only the reviewer/mentor signs off; if solo, paste their written sign-off.

**Merge conflicts in `PROGRESS_LOG.md`:** this file will be edited by everyone, so conflicts are normal. Pull/rebase `main` before opening/updating a PR. If a conflict occurs, keep **both** entries, append yours after existing entries for that phase unless dates clearly place it earlier, and never drop another person’s text. Do not resolve the conflict by overwriting the file with one side.

## 6. Pull requests

### Every slice

```powershell
git push -u origin <branch-name>
```

Then open a pull request on GitHub and fill in `.github/pull_request_template.md`. A draft PR while work is in progress is encouraged; convert it to ready-for-review only when tests pass and the log is complete. Link the issue if you use issues.

A good PR contains:

- one slice, with a title like `Phase 1: deterministic four-way Adult split`;
- a short “what and why” in your own words;
- the commands run and the real test output (or a clear summary plus a link to the log entry);
- a note on contract changes, if any, and a link to the doc update;
- the updated `PROGRESS_LOG.md` entry;
- screenshots for UI changes;
- disclosure of any AI override (see `AGENTS.md` §6) and how you verified/understood that part.

### Review and merge

- **Team:** at least one other contributor reviews. The reviewer checks the contract, phase checklist, real evidence and commit hygiene, and asks at least one “why” question about the code or design. Approve only when the author can answer and the PR is ready.
- **Solo:** self-review the full diff using the PR checklist, confirm tests and log, ask the mentor to review your explanation/slice at the phase gate or when stuck. Do not write a mentor sign-off yourself.
- Address every review comment or reply with a reason. Do not resolve a comment by silently changing unrelated code.
- **Squash and merge** is recommended so each slice is one clean commit on `main` (your branch commits remain linked). Delete the branch afterward.
- After merge, sync local `main` before starting the next branch.
- Revert or fix forward immediately if `main` breaks; never leave it red.

### Issues (recommended for teams)

For each slice, create an issue from the phase guide with the slice name, owner and acceptance criteria/tests. Comment “claimed” before starting; close it with `Closes #<number>` in the PR. For solo work, issues are optional but useful as a visible to-do list.

## 7. Phase gates on GitHub

A phase is not complete because the code is merged. When all slices are done:

1. Fill in the phase gate report in `docs/PROGRESS_LOG.md` (checklist, real test/build output, real results, plain-language explanation, viva answers).
2. Open a PR (for example `Phase 1 gate: data and baseline models`) containing the report and any docs updates. Do not start the next phase.
3. Reviewer/mentor checks the evidence, asks **three viva questions** and reviews the answers. If something is missing or not understood, they request changes/teach-back; the student fixes and re-requests review.
4. When approved, the mentor/owner records the sign-off line in the gate report. Merge the gate PR.
5. Only then create branches for the next phase.

If you are working solo with an external mentor (for example in chat): send them the gate report and evidence, wait for their written review, paste that outcome into the log, commit it, and merge your gate PR. Do not mark a gate passed without their actual review.

Phase 5 uses the same process for the final submission tag/release.

## 8. Working with AI on a PR

- All AI tools must follow `AGENTS.md`: teach, question, review and hint; no code generation by default; no commits or pushes by the agent.
- If you use Mentor Mode normally, there is nothing special to disclose for AI-written code because the agent did not write it. Disclosing that you used AI for explanations/review is still good practice if it shaped your design.
- If you explicitly used the **Override** in `AGENTS.md` §6, say so in the PR and log: what part was AI-written, what you checked, what tests pass and how you can explain it. The reviewer may ask you to explain that part in detail before approving.
- Never copy AI code or tests you cannot explain, even if they pass. Reviewer questions are part of the learning; “the AI wrote it” is not an acceptable answer for merge.

## 9. Common problems

| Situation | What to do |
|---|---|
| You started work on `main` by mistake | Create a branch from your current state (`git switch -c phase-1/slice-name`), commit there, then reset `main` to `origin/main` without losing your branch. Ask if unsure. |
| `git pull` says divergent branches | Do not force. Run `git pull --rebase` on your own feature branch and resolve conflicts; ask for help if unsure. |
| You accidentally staged data/`.venv`/a database | Unstage with `git restore --staged <path>`, check `.gitignore`, and confirm with `git status`. |
| Tests pass locally but fail in PR | Re-read the real CI/log output, reproduce with the same command, and commit the fix. Do not delete or skip the test. |
| You and a teammate edited the same log section | Resolve by keeping both entries; re-run tests if code also overlapped; commit the merge. |
| You cannot finish before a break | Push the branch, open/update a draft PR, mark the log entry `in progress` or `blocked`, and list the exact next step. |
| You think the contract/plan is wrong | Stop, note the evidence and trade-off, open an issue/ask the mentor. Update `docs/CONTRACTS.md` first when approved, then the code. |

## 10. Command cheat sheet

```powershell
# Start a session
git switch main
git pull --ff-only
git switch -c phase-1/adult-split

# Check work
git status
git diff
git diff --cached --stat

# Commit and push
git add <specific files>
git commit -m "feat(split): add deterministic four-way Adult split"
git push -u origin phase-1/adult-split

# Sync main after your PR is merged
git switch main
git pull --ff-only
git branch -d phase-1/adult-split
```

Only `git add` the files you mean to commit; avoid `git add .` unless you have just checked `git status` and `.gitignore` is working.
