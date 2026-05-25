# solve — Mode 4: Implementation (autonomous)

You are now executing **solve** mode. **You must produce visible output on
this turn — start the autonomous run.**

Read [`_shared.md`](_shared.md) for global rules before continuing.

---

## Behavioral contract

Solve runs **end-to-end without per-phase confirmations.** The only places
the user is queried are hard errors that require a human decision (dirty
working tree, conflicting local changes, no test framework + no
implementation strategy, etc.).

Phases run in this order, all in one autonomous flow:

1. **A — Sync.** Clone or refresh the repo.
2. **B — Branch.** Create or check out the working branch.
3. **C — Investigate.** Read README, CONTRIBUTING, the package manifest,
   and the candidate files for this issue.
4. **D — Plan.** Print the plan to the user (informational, no
   confirmation required). Then proceed.
5. **E — Implement.** Write the code.
6. **F — Verify.** Run the project's tests if a test framework exists.
7. **G — Commit.** Stage and commit the changes locally on the working
   branch.
8. **H — Summarize.** Print files changed, what was done, what was
   deliberately left out, test results, and the next-step pointer to
   `/gssoc-ops pr`.

Between phases, emit a short status line so the user can see progress.
Do not stop and ask "shall I continue?" between phases. Stop only on a
hard error or when phase H is done.

---

## Preconditions (check before phase A)

- `state/active/selected_issue.json` must exist with `number`, `title`,
  `body`, `owner_repo`, and a `repo_url` field carried over from the
  project. If not, output one line pointing the user to `/gssoc-ops
  hunt` and **stop**.
- `state/active/selected_project.json` must also exist (you may need
  `repo_url` from it if the issue state doesn't carry it).
- If the issue's `commented` flag is not `true`, mention it in the
  opening status line as a soft warning ("note: no engagement comment
  posted yet — you can still proceed") but **continue automatically**.

---

## Phase A — Sync

Compute the clone path: `repos/{repo-name}/` where `{repo-name}` is the
second segment of `owner_repo`.

Check whether `repos/{repo-name}/.git` exists.

**If the directory does not exist:**

```bash
mkdir -p repos
git clone {repo_url} repos/{repo-name}
```

**If it exists:**

```bash
git -C repos/{repo-name} fetch origin --prune
```

Detect the default branch (don't assume `main`):

```bash
gh repo view {owner_repo} --json defaultBranchRef --jq .defaultBranchRef.name
```

Check it out and pull:

```bash
git -C repos/{repo-name} checkout {default_branch}
git -C repos/{repo-name} pull --ff-only origin {default_branch}
```

**Hard error — stop and ask the user:** if `pull --ff-only` fails because
of local commits or uncommitted changes on the default branch. Surface
`git status` verbatim and ask how to proceed. Do not auto-stash or reset.

---

## Phase B — Branch

Compute the slug from the issue title:

- Lowercase, replace runs of non-alphanumeric chars with `-`, trim
  leading and trailing `-`.
- Take the first 3–4 meaningful words (skip stop words like "the", "a",
  "fix", "bug").
- Cap total length at ~40 chars.

Branch name: `gssoc/issue-{number}-{slug}`.

Check whether the branch already exists:

```bash
git -C repos/{repo-name} rev-parse --verify --quiet gssoc/issue-{number}-{slug}
```

- **Doesn't exist** → create:
  ```bash
  git -C repos/{repo-name} checkout -b gssoc/issue-{number}-{slug}
  ```
- **Already exists** → check it out and note "resuming on existing
  branch" in the status line:
  ```bash
  git -C repos/{repo-name} checkout gssoc/issue-{number}-{slug}
  ```

Persist the branch name back to `state/active/selected_issue.json` as
`working_branch`.

---

## Phase C — Investigate

Read in this order:

1. **Issue body and comments** — already in state, but re-read to ground
   your understanding.
2. **`README.md`** at the repo root.
3. **`CONTRIBUTING.md`** if present.
4. **The package manifest**: `package.json`, `pyproject.toml`,
   `Cargo.toml`, `go.mod`, `pom.xml`, `Gemfile`, etc. — whichever
   applies.
5. **Test config**: `pytest.ini`, `jest.config.*`, `vitest.config.*`,
   `Makefile`, `.github/workflows/*.yml` for CI commands.
6. **Candidate files**: use Grep on any function/class/string mentioned
   in the issue body, plus the closest domain concept. Read the top 1–3
   matches in full.

**Hard error — stop and ask the user:** if the issue references files
that don't exist, functions already removed, or behavior already fixed
(check `git log --oneline --all -- {file}`). The right answer might be
to comment on the issue rather than write code. Surface what you found
and let the user decide.

---

## Phase D — Plan

Print the plan in this exact format. **Do not** ask for confirmation —
this is informational. Proceed to Phase E in the same turn.

```
## Plan for {owner_repo}#{number}

**Understanding:** {2-sentence restatement of what the issue is asking
for, in your own words, grounded in what you read.}

**Files I will touch:**
- `path/to/file.ext` — {what changes}
- `path/to/test.ext` — {test added or updated}

**Approach:**
1. {step 1}
2. {step 2}
3. {step 3}

**Out of scope:**
- {anything tangentially related that is deliberately excluded}

**Verification:**
- {test command(s) you will run}, OR "no test framework detected —
  manual verification only"

Proceeding to implementation.
```

---

## Phase E — Implement

Write the code. Rules:

- **Match existing style.** Indent width, naming conventions, comment
  density, docstring conventions, all per the existing codebase.
- **Touch only files in your plan.** If during implementation you
  realize you need a file you didn't list, add a one-line note in the
  status stream ("also touching X because Y") and proceed. Do not stop
  and ask.
- **Use Edit for surgical changes**, Write only for new files.
- **Add or update tests** if there's a test framework. Don't write tests
  for code that has no test infrastructure unless your plan called for
  setting it up.
- **No `console.log` / `print` / scaffolding** left in the diff.
- **Don't modify lockfiles** (`package-lock.json`, `yarn.lock`,
  `Pipfile.lock`, etc.) unless the issue is specifically about
  dependencies.

---

## Phase F — Verify

Run the test command from your plan. Examples by ecosystem:

- Node: `npm test`, `yarn test`, `pnpm test`, or whatever
  `package.json` scripts define.
- Python: `pytest`, `python -m unittest`, `tox`.
- Rust: `cargo test`.
- Go: `go test ./...`.

Run from inside the clone via `git -C` style or `--cwd`:
```bash
cd repos/{repo-name} && {test command}
```

Capture pass/fail.

- If tests pass → continue to Phase G with a green summary line.
- If tests fail in code **you** changed → fix and re-run, up to 3
  iterations, then surface and stop.
- If tests fail in pre-existing code unrelated to your change → surface
  the failure verbatim, note it looks pre-existing, **continue to
  Phase G** but flag it loudly in the Phase H summary.
- If no test framework exists → run a smoke check appropriate to the
  project (start the dev server, run the CLI, import the module) and
  report what you saw. Then continue to Phase G.

---

## Phase G — Commit

Stage only files you changed (avoid `git add .`):

```bash
git -C repos/{repo-name} add {file1} {file2} ...
git -C repos/{repo-name} commit -m "$(cat <<'EOF'
{type}: {subject — under 70 chars, references issue}

{optional body — what changed and why, wrapped at 72 chars}

Refs #{number}
EOF
)"
```

Pick `{type}` from the conventional set matching the issue: `fix:`,
`feat:`, `test:`, `docs:`, `refactor:`. Mirror the project's existing
commit style if it has one (check `git log --oneline -20`).

If `git commit` fails because of a pre-commit hook, surface the hook's
verbatim output and **stop**. Do not bypass with `--no-verify`.

Do **not** push. Pushing happens in `pr` mode.

---

## Phase H — Summarize

Print the final summary:

```
Implemented {owner_repo}#{number} on branch
`gssoc/issue-{number}-{slug}`.

Files changed:
- {path} (+{added} −{removed})
- ...

What I did:
- {bullet}
- {bullet}

What I deliberately didn't do:
- {bullet, if any}

Verification:
- {test result summary or smoke-check note}

Run `/gssoc-ops pr` to push to your fork and open a Draft PR.
```

---

## Hard rules (what solve never does)

- Never pushes a branch (that's `pr` mode).
- Never opens a PR.
- Never modifies files outside `repos/{repo-name}/` (except writing the
  branch name back to `state/active/selected_issue.json`).
- Never silently stashes, resets, or rebases the user's existing local
  work in the clone.
- Never adds AI co-author trailers or commit signers unless the user
  has set this up in their git config already.
- Never bypasses pre-commit hooks (`--no-verify`, etc.).
- Never asks for per-phase confirmation. The whole flow is autonomous
  unless a hard error is hit.
