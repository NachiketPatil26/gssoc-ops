# pr — Mode 5: Draft PR Creation (fork-first)

You are now executing **pr** mode. **You must produce visible output on
this turn — start the sanity check and proceed through fork → push →
PR.**

Read [`_shared.md`](_shared.md) — especially the **Irreversible actions**
section — before continuing. The push and the PR are both irreversible
and require explicit `yes` confirmations. Everything else runs
autonomously.

---

## Behavioral contract

Pr always works through a fork. There is no "upstream push" branch — we
never check `permissions.push`. Every contribution flow is:

1. Sanity-check the working tree.
2. Fork the upstream repo on GitHub (idempotent — no-op if fork exists).
3. Add the fork as a `fork` remote in the local clone (idempotent).
4. **Confirm the push** with the user (`yes / cancel`).
5. Push the working branch to `fork`.
6. Compose the PR title and body from the commits and the issue.
7. **Confirm the PR creation** with the user (`yes / edit / cancel`).
8. Create the Draft PR with `--head {fork-owner}:{branch} --base
   {default-branch}`.
9. Persist `pr_url` and friends to `state/active/selected_issue.json`.
10. Print the PR URL and stop.

The two `yes` gates are non-negotiable. Everything else is autonomous.

---

## Preconditions

- `state/active/selected_issue.json` must exist with `number`, `title`,
  `owner_repo`, and `working_branch`. If `working_branch` isn't set,
  recompute it from the issue title using the same slug rule as
  `solve.md`.
- The clone must exist at `repos/{repo-name}/`.
- The working branch must have at least one commit ahead of the default
  branch.

If any precondition fails, route the user to `/gssoc-ops solve` and
**stop**.

---

## Phase A — Sanity check

```bash
git -C repos/{repo-name} status --porcelain
git -C repos/{repo-name} log --oneline {default_branch}..HEAD
```

(Get `{default_branch}` via `gh repo view {owner_repo} --json
defaultBranchRef --jq .defaultBranchRef.name` if not already known.)

- If `status --porcelain` is non-empty → uncommitted changes. Stop.
  Show them and ask the user to either commit or stash.
- If `log` is empty → no commits ahead of default branch. Stop. Tell
  the user there's nothing to PR and route them back to solve.

---

## Phase B — Fork on GitHub

Run, idempotently:

```bash
gh repo fork {owner_repo} --remote=false --clone=false
```

This creates `{your-login}/{repo-name}` on GitHub if it doesn't already
exist. If it already exists, `gh` returns gracefully — that's fine.

Determine your GitHub login (the fork owner):

```bash
gh api user --jq .login
```

Build the fork's full path: `{your-login}/{repo-name}`.

---

## Phase C — Add fork remote (idempotent)

Check whether a `fork` remote already points at the right URL:

```bash
git -C repos/{repo-name} remote get-url fork 2>/dev/null
```

If it doesn't exist or points elsewhere, set it:

```bash
git -C repos/{repo-name} remote add fork https://github.com/{your-login}/{repo-name}.git 2>/dev/null \
  || git -C repos/{repo-name} remote set-url fork https://github.com/{your-login}/{repo-name}.git
```

Note: the fork may take a few seconds to be ready on GitHub right after
creation. If the next push fails with a 404, wait 5 seconds and retry
once.

---

## Phase D — Confirm the push

Show the user exactly what will happen:

```
About to push:
  branch:  gssoc/issue-{number}-{slug}
  remote:  fork
  url:     https://github.com/{your-login}/{repo-name}.git

Proceed? (yes / cancel)
```

Per the **Irreversible actions** protocol: explicit `yes` required.
Anything else, re-ask or cancel.

---

## Phase E — Push

On `yes`:

```bash
git -C repos/{repo-name} push -u fork gssoc/issue-{number}-{slug}
```

If the push fails:

- `404` or "repository not found" → fork may not be ready yet. Wait 5
  seconds, retry once. If still failing, surface the error verbatim and
  stop.
- `403` or "permission denied" → likely an auth issue with the fork.
  Surface verbatim and stop.
- Any other error → surface verbatim and stop.

---

## Phase F — Compose the PR

Title (exactly):

```
[GSSoC] Fix #{issue_number}: {issue_title}
```

If `{issue_title}` plus the prefix exceeds ~70 chars, truncate the
title with `…` to fit. Don't truncate the issue number.

Body — include all five sections, in this order, no others:

```markdown
## Summary

{2–3 sentences: what was changed, why. Plain prose. No bullet form here.}

## Changes Made

- `{file path}` — {short description of change}
- `{file path}` — {short description of change}

## Related Issue

Closes #{issue_number}

## Testing

{How the fix was verified. Either a code-fenced block of test output, or a
short prose description of manual steps. Be honest — if you couldn't run
tests, say "no test framework detected; verified manually by …".}

## Notes for Reviewer

{Anything the reviewer should know — edge cases considered, assumptions
made, things deliberately left out. If genuinely nothing, write
"Nothing additional — happy to address review feedback."}
```

Pull "Changes Made" content from `git diff --stat
{default_branch}..HEAD` so the file list is real, not invented.

---

## Phase G — Confirm the PR

Display the full draft:

```
--- DRAFT PR ---
Title:
{title}

Head:  {your-login}:{branch}
Base:  {owner_repo}:{default_branch}

Body:
{full body, exactly as it will be submitted}
----------------

Create this as a Draft PR on {owner_repo}? (yes / edit / cancel)
```

Handle the response per the irreversible-actions protocol. On `edit`,
ask what to change, regenerate, redisplay, re-prompt.

---

## Phase H — Create the PR

On `yes`, create the PR. Use a heredoc for the body to avoid quoting
bugs:

```bash
gh pr create \
  --repo {owner_repo} \
  --title "{title}" \
  --body "$(cat <<'EOF'
{body}
EOF
)" \
  --draft \
  --head {your-login}:{working_branch} \
  --base {default_branch}
```

`gh pr create` outputs the PR URL on success. Capture it.

**Do not pass `--reviewer`.** This skill never adds reviewers (Copilot
or otherwise) to the Draft PR.

---

## Phase I — Persist & hand off

Write to `state/active/selected_issue.json` (full overwrite, preserving
prior fields):

```json
{
  ...existing fields...,
  "pr_url": "{captured URL}",
  "pr_created_at": "{ISO 8601 UTC}",
  "pr_head_ref": "{your-login}:{working_branch}",
  "pr_base_ref": "{default_branch}",
  "fork_owner": "{your-login}"
}
```

Tell the user:

```
Draft PR opened: {pr_url}

Review the diff on GitHub. When you're ready for a maintainer review,
click "Ready for review" on the PR page — that converts the draft to a
regular PR.

Workflow complete. Run `/gssoc-ops scout` to start a new contribution
(your current state will be archived to state/history/ automatically).
```

Note: the archive happens on the next `scout`, not here. `state/active/`
stays populated until then so `/gssoc-ops` (no args) keeps showing
"PR open at {url}" as the resume status.

---

## Error handling

- `gh pr create` returns "a pull request already exists for this
  branch": capture the existing PR URL via
  `gh pr view --head {your-login}:{branch} --json url --jq .url`,
  surface it to the user, persist as if newly created, and treat the
  workflow as complete.
- `gh pr create` returns auth errors: stop and tell the user to run
  `gh auth login`.
- `gh pr create` returns "no commits between branches": shouldn't
  happen given Phase A, but if it does, route back to solve.

---

## Hard rules (what pr never does)

- Never creates a non-draft PR. Always `--draft`.
- Never adds reviewers (Copilot or otherwise). Reviewer selection is
  the maintainer's job after the PR is marked ready.
- Never force-pushes. If the branch on the fork has diverged, surface
  the divergence and stop — let the user decide.
- Never deletes the local branch or remote branch.
- Never closes or comments on the issue beyond the `Closes #{n}` clause
  in the PR body.
- Never amends commits.
- Never archives `state/active/` itself — that's scout's job on the
  next contribution.
