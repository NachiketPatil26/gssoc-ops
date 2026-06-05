---
name: gssoc-ops
description: Agentic workflow for contributing to GirlScript Summer of Code — discover projects, hunt tractable issues, engage maintainers, implement fixes, and open Draft PRs. Invoke with no argument for a menu, or with one of scout / hunt / engage / solve / pr.
user_invocable: true
argument-hint: "[scout | hunt | engage | solve | pr]"
---

# gssoc-ops — entrypoint

You have just been invoked as the **gssoc-ops** skill. **You must produce
visible output on this turn.** Do not just read files and stop.

## Step 0 — Preflight (first invocation only)

Check whether `state/.preflight-ok` exists. **If it does, skip this
entire step** — the user has already passed the checks once.

If it does not exist, run all of the following checks before doing
anything else. Run independent ones in parallel via Bash where possible.

1. **`gh` CLI installed**: `command -v gh`. If missing, output:

   ```
   GitHub CLI (`gh`) is not installed. Install it from
   https://cli.github.com/ then re-run /gssoc-ops.
   ```

   Stop.

2. **`git` installed**: `command -v git`. If missing, tell the user to
   install git, then stop.

3. **`jq` installed**: `command -v jq`. If missing, tell the user to
   install `jq` (used by `gh` for JSON parsing), then stop.

4. **`gh auth status`** — run it and check for "Logged in to". If the
   user is not authenticated, output:

   ```
   GitHub CLI is not authenticated. Run `gh auth login` in your
   terminal (it requires interactive input I can't provide), then
   re-run /gssoc-ops.
   ```

   Stop.

5. **`git config user.name` and `user.email`** — `git config --get
   user.name && git config --get user.email`. If either is empty,
   output:

   ```
   Git identity isn't set. Run:
     git config --global user.name "Your Name"
     git config --global user.email "you@example.com"
   Then re-run /gssoc-ops.
   ```

   Stop.

6. **`projects.json` present**: stat the file. If missing, tell the user
   the skill needs `projects.json` at the repo root, point them at the
   README's "Refresh the project list" section, then stop.

If **all six checks pass**, write a marker file so this gauntlet only
runs once per checkout: `mkdir -p state && touch state/.preflight-ok`.

Then output one line summarizing what was verified, e.g.:

```
Preflight OK — gh authenticated as {login}, git identity set, projects.json found ({N} projects).
```

Then continue to Step 1.

## Step 1 — Bootstrap (always)

Use the Read tool to read these two files if they exist (ignore "file not
found" errors silently):

- `state/active/selected_project.json`
- `state/active/selected_issue.json`

Then build a one-line "where you are" status:

- No state → "No project selected yet."
- Project only → "On project **{name}** ({owner_repo}). No issue picked yet."
- Project + issue (not commented) → "On {owner_repo}#{number}: {title}. Comment not posted."
- Project + issue + commented (no PR) → "On {owner_repo}#{number}, comment posted. Ready to solve."
- Project + issue + PR URL → "PR open at {url}. Workflow complete — start a new contribution with `/gssoc-ops scout`."

## Step 2 — Route on `$ARGUMENTS`

The argument the user passed when invoking `/gssoc-ops` is one of:
`scout`, `hunt`, `engage`, `solve`, `pr`, or empty/unrecognized.

Resolve the mode now:

- `scout` → Read [`scout.md`](scout.md) and follow it. **Output the
  numbered project table or a clear "no projects yet" prompt this turn.**
- `hunt` → Read [`hunt.md`](hunt.md) and follow it. **Output the issue
  shortlist or a precondition error this turn.**
- `engage` → Read [`engage.md`](engage.md) and follow it. **Output the
  draft comment or a precondition error this turn.**
- `solve` → Read [`solve.md`](solve.md) and follow it. **Begin the
  autonomous run on this turn.** Solve is end-to-end with no per-phase
  confirmations — clone → branch → investigate → plan → implement → test
  → commit, all in one flow. Stop only on hard errors or when done.
- `pr` → Read [`pr.md`](pr.md) and follow it. **Begin the sanity check on
  this turn.** Pr keeps two confirmation gates (push, create), but
  everything else is autonomous.
- Empty argument or unrecognized → render the menu in Step 3.

If a required precondition is missing (e.g. the user invoked `hunt` but
`state/active/selected_project.json` does not exist), do not silently abort.
Print one short sentence telling the user which upstream mode to run
first, then stop.

## Step 3 — Menu (only when no argument was passed)

Output the bootstrap status line from Step 1, then exactly:

```
gssoc-ops — pick a mode:

  /gssoc-ops scout     Pick a GSSoC project from the official list
  /gssoc-ops hunt      Find a tractable issue in the chosen project
  /gssoc-ops engage    Draft and post a "please assign me" comment
  /gssoc-ops solve     Clone, plan, implement, test, commit (autonomous)
  /gssoc-ops pr        Push to your fork and open a Draft PR
```

## Always-on rules (read before acting)

Before any irreversible action — `gh issue comment`, `gh pr create`, any
`git push` — you **must** read [`_shared.md`](_shared.md) and obey its
confirmation protocol verbatim. Do not skip the explicit `(yes / edit /
cancel)` prompt. Do not paraphrase it.

Path conventions:

- Project root (cwd): the repo root where this skill is checked out.
  All paths in this skill are relative to that root, so the skill works
  wherever it's cloned.
- **Active state**: `state/active/selected_project.json`,
  `state/active/selected_issue.json`. Created on demand.
- **Archived state**: `state/history/{slug}/` — populated by scout when
  a new project is picked while an active contribution exists. See
  `_shared.md` for the slug rule.
- **Cloned repos**: `repos/{repo-name}/`. One clone per upstream repo,
  branches per issue. Never re-cloned for a different issue on the same
  repo.
- **Working branch**: `gssoc/issue-{number}-{slug}`.
- **Cached project table**: `PROJECTS.md` at the project root, plus
  `PROJECT.md` as a compatibility alias — generated by scout, reused on
  subsequent scouts when `projects.json` is unchanged.

This skill **always works through a fork**. Do not check `permissions.push`
on upstream. The `pr` mode forks (idempotent), pushes to the fork, and
opens the PR with `--head {your-login}:{branch}`.

This skill **never** adds reviewers (Copilot or otherwise) to the Draft
PR. Reviewer selection is the maintainer's responsibility.
