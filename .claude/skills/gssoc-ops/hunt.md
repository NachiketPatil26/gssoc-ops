# hunt — Mode 2: Issue Hunting

You are now executing **hunt** mode. **You must produce visible output on
this turn — at minimum, the shortlist table or a clear precondition error.**

Read [`_shared.md`](_shared.md) for global rules before continuing.

## On this turn, do these steps in order

1. **Read state.** Read `state/active/selected_project.json` from the project
   root. If the file does not exist, output one line:
   `No project selected — run /gssoc-ops scout first.` Then **stop**.
2. **Extract `owner_repo`.** If it is missing or empty, output one line
   explaining the project lacks a parseable repo path, suggest re-running
   scout with a different selection, then stop.
3. **Call `gh issue list`** per the command in step 1 of the Workflow
   section below. Surface verbatim errors if it fails.
4. **Classify, filter, render the shortlist table on this turn**, per the
   rest of the file. Do not Read files and stop silently.

Below is the full mode reference.

---

## Preconditions

- `state/active/selected_project.json` must exist. If not, tell the user to run
  `/gssoc-ops scout` first and stop.
- The selected project must have a non-empty `owner_repo`. If missing, tell
  the user the project lacks a parseable repo path and ask them to re-run
  scout with a different selection.

---

## Workflow

### 1. Fetch open issues

Run, via the Bash tool:

```bash
gh issue list \
  --repo {owner_repo} \
  --state open \
  --limit 150 \
  --json number,title,body,assignees,labels,comments,createdAt,updatedAt
```

Substitute `{owner_repo}` from `state/active/selected_project.json`.

If `gh` returns an auth error (`HTTP 401`, "could not prompt", "not
authenticated"), stop. Tell the user: "GitHub CLI isn't authenticated. Run
`gh auth login` in your terminal, then come back and re-run hunt."

If `gh` returns a 404, stop. Tell the user the repo isn't reachable (private,
moved, or typo in `owner_repo`) and quote the verbatim error.

### 2. Classify each issue (LOW / MEDIUM / HIGH)

Read each issue's `title`, `body`, and the `comments` array (the `gh` JSON
output gives a count plus recent comments depending on the field). Reason
about complexity using this rubric:

**LOW — skip:**
- Pure documentation: README edits, typo fixes, broken links
- Adding a badge, updating a changelog, fixing markdown formatting
- Trivially small — solvable in under 10 lines with no real logic

**MEDIUM — target:**
- Well-scoped bug fix with clear reproduction steps
- Adding a specific, clearly-described feature or model implementation
- Writing or fixing tests for existing functionality
- Implementing a well-defined algorithm described in the issue
- Moderate scope — touches one part of the codebase, not the whole thing

**HIGH — skip:**
- Requires architectural decisions or multi-file refactoring
- Needs deep domain expertise with no starter guidance
- Vague or underspecified ("improve performance" with no detail)
- Spans many files across the codebase

Be honest about uncertainty. If you can't decide between MEDIUM and HIGH,
default to HIGH and skip — better to surface fewer good candidates than to
shortlist something the user will bounce off.

### 3. Apply the assignment filter to MEDIUM issues

For each MEDIUM issue, inspect `assignees` and `comments`:

- **Preferred** — `assignees` is empty.
- **Acceptable** — has assignees but no comment from any of those assignees
  in the last 14 days. "Last 14 days" is computed against the current date.
  If `gh issue list --json comments` doesn't expose author info richly enough
  to verify this, fall back to the issue's `updatedAt` — if it's older than
  14 days and the assignee hasn't pushed visible activity, treat as
  acceptable.
- **Skip** — has assignees with comments from any of them in the last 14
  days. The maintainer is actively working it; don't poach.

If you needed to fall back to `updatedAt` for any issue, mention it in a
one-line note above the table so the user knows the signal is approximate.

### 4. Render the shortlist

Markdown numbered table:

```
| # | Issue # | Title | Assigned? | Last Activity | Why Medium |
```

Columns:
- **#** — 1-indexed selection number.
- **Issue #** — link to the issue: `[#123]({html_url})`. If `html_url` isn't
  in the JSON output, build it from `owner_repo` and `number`:
  `https://github.com/{owner_repo}/issues/{number}`.
- **Title** — issue title, truncated to ~70 chars with `…` if longer.
- **Assigned?** — "no" / "stalled ({assignee_login})".
- **Last Activity** — relative ("3 days ago", "2 weeks ago") computed from
  `updatedAt`.
- **Why Medium** — your **actual one-sentence reasoning** for why you put
  this in MEDIUM. Not a label. Not boilerplate. Each row must be different.

Above the table, print a one-line summary: e.g. "Scanned 87 open issues — 12
medium-complexity, 6 unassigned or stalled." Cap the table at 15 entries; if
more qualify, mention the cap and say "ask to see more if none of these
fit."

### 5. Prompt for selection

End with: "Which issue would you like to work on? Enter the number."

### 6. Handle the reply

When the user replies with a number `N`:

- Validate the range against the displayed shortlist.
- Build the persisted issue object — start from the issue's full `gh`
  payload (number, title, body, assignees, labels, comments, createdAt,
  updatedAt) and add:
  - `owner_repo` (from `selected_project.json`)
  - `html_url` (computed if not present)
  - `selected_at` (current ISO 8601 UTC)
- Write the object to `state/active/selected_issue.json` (full overwrite — do not
  merge with prior contents).
- Confirm:

  ```
  Locked in on {owner_repo}#{number}: {title}.
  Run `/gssoc-ops engage` to draft your assignment comment.
  ```

If the user types an issue number that's *open* but not on the shortlist
(e.g. they want a HIGH or LOW issue), allow it but warn them once: "That
issue is outside the medium-complexity shortlist — proceed anyway? (yes /
cancel)". On "yes", proceed. On anything else, cancel.

---

## Empty-shortlist handling

If no MEDIUM issues survive the assignment filter:

- Tell the user the count of MEDIUM issues that exist but are actively
  assigned, and the count of LOW / HIGH issues that exist.
- Ask: "Want me to (1) show actively-assigned medium issues, (2) widen to
  HIGH, (3) widen to LOW, or (4) skip and try a different project?"
- Act on the reply. For (4), suggest re-running `/gssoc-ops scout`.

---

## Pagination

`--limit 150` is the working ceiling. If the repo's `open_issues` count from
`selected_project.json` is greater than 150, mention it once: "Repo has 200+
open issues; I'm scanning the most recent 150." Don't auto-paginate unless
the user asks for it. If they do, fetch a second page with
`--search "is:issue is:open created:<{oldest_seen_iso_date}"` and merge.

---

## What hunt never does

- Doesn't comment, assign itself, or react to issues. It only reads.
- Doesn't filter out issues based on label alone (e.g. labels like
  "good-first-issue" don't auto-promote; the rubric is the rubric). Labels
  are useful evidence but not decisive.
- Doesn't speculate about the assignee's intent. If you can't tell whether
  an assignee is active, default to "skip" — don't manufacture a story.
