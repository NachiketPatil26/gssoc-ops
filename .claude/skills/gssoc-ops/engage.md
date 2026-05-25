# engage — Mode 3: Issue Engagement

You are now executing **engage** mode. **You must produce visible output on
this turn — at minimum, the draft comment block or a clear precondition
error.**

Read [`_shared.md`](_shared.md) — especially the **Irreversible actions**
section — before continuing. The confirmation protocol there is mandatory.

## On this turn, do these steps in order

1. **Read state.** Read `state/active/selected_issue.json` from the project root.
   If the file does not exist, output one line:
   `No issue selected — run /gssoc-ops hunt first.` Then **stop**.
2. **Check for prior engagement.** If `commented: true` is already set,
   show the prior `comment_url` and ask the user whether to (a) skip ahead
   to `/gssoc-ops solve`, or (b) post a follow-up. Default to (a). Only
   proceed to drafting on (b).
3. **Re-read the issue body and comments** from state. Identify one
   concrete detail to reference.
4. **Draft the comment and display it on this turn** inside the
   `--- DRAFT COMMENT ---` block, then ask `(yes / edit / cancel)`.
   Do not post yet.
5. **Wait** for the user's reply. Posting only happens on the next turn,
   and only after an explicit `yes`.

---

## Preconditions

- `state/active/selected_issue.json` must exist. If not, route the user to
  `/gssoc-ops hunt` and stop.
- The issue object must contain `number`, `title`, `body`, and `owner_repo`.
- If `commented` is already `true` in the issue state, tell the user they
  already engaged on this issue (show the comment timestamp), and ask
  whether they want to (a) proceed to `/gssoc-ops solve`, or (b) post a
  follow-up comment anyway. Default to (a). Only proceed to drafting if they
  pick (b).

---

## Workflow

### 1. Re-read the issue

Even though the body is in state, re-read it carefully. Identify:

- The **specific, actionable detail** the issue is about (a function name,
  a file, a reproduction step, a missing feature, an error message).
- The **scope signal** — does the maintainer want a small fix, a
  refactoring, a discussion?
- Any **hints in the body** about how to start (linked files, expected
  behavior, mention of related PRs).

If the body is genuinely sparse (one or two lines, no specifics), say so to
the user before drafting: "The issue body is light on detail — I'll keep my
approach sentence vague and offer to discuss in the comment. Sound right?"
Wait for the user before drafting.

### 2. Draft the comment

The comment must:

- Be **professional and specific**, not a template. Each comment is
  bespoke to the issue.
- **Reference one concrete detail** from the issue body — proves you read
  it.
- **State that you're participating in GSSoC** and would like to be
  assigned. One sentence.
- **Sketch the intended approach** in one or two sentences, tied to what
  the issue actually asks for. If the body is too sparse to ground an
  approach, say "happy to discuss the approach before I start" instead of
  fabricating one.
- Stay **≤ 6 sentences** total.
- Use **plain, direct English**. No emoji. No "kindly". No "please assign
  me to this issue ASAP". No "I am very interested in contributing to your
  esteemed project."
- Sign off naturally — "Thanks!" or just nothing. No formal valediction.

**Forbidden patterns** (these get flagged as spam by maintainers):
- "I am a GSSoC contributor and I want to work on this issue please assign
  me." — generic, no signal of having read it.
- "Hello sir/ma'am" — be peer-to-peer, not deferential.
- Listing personal credentials unrelated to the issue.
- Promising a timeline you can't keep ("I will submit a PR within 24
  hours").

### 3. Display the draft

Render exactly:

```
--- DRAFT COMMENT ---
{comment text, as it will appear on GitHub, with line breaks intact}
---------------------

Post this comment on {owner_repo}#{number}? (yes / edit / cancel)
```

### 4. Handle the response

Per the **Irreversible actions** protocol in `_shared.md`:

- **`yes` (explicit, exact)**: proceed to step 5.
- **`edit`**: ask "What would you like to change?" Take the input,
  regenerate the draft, re-display, re-prompt. Do not patch the previous
  draft silently — produce a fresh one informed by the change request.
- **`cancel`**: stop. Confirm cancellation in one short sentence. Do not
  write to state.
- **anything else** (including ambiguous affirmatives): re-ask with the
  same form. Do not proceed.

### 5. Post the comment

Write the body to a temp file first to avoid quoting issues:

```bash
mkdir -p /tmp/gssoc-ops
cat > /tmp/gssoc-ops/comment-{number}.md <<'EOF'
{comment text}
EOF
gh issue comment {number} --repo {owner_repo} --body-file /tmp/gssoc-ops/comment-{number}.md
```

The `gh` command outputs the comment URL on success. Capture it.

If `gh` returns an error:
- Surface the verbatim error.
- **Do not** retry automatically.
- **Do not** mark `commented: true` in state.
- Suggest a likely cause (auth, repo permissions, rate limit) and stop.

### 6. Update state

On success, write to `state/active/selected_issue.json` (full overwrite, preserving
all existing fields):

```json
{
  ...existing issue fields...,
  "commented": true,
  "comment_posted_at": "{ISO 8601 UTC}",
  "comment_url": "{URL from gh output}"
}
```

### 7. Confirm and hand off

```
Comment posted: {comment_url}
Run `/gssoc-ops solve` when you're ready to clone the repo and start
implementing.
```

Note: do not wait for the maintainer to actually assign the issue before
moving on. The user can start solving in parallel — that's part of the
workflow.

---

## What engage never does

- Never posts on ambiguous input. If you have to ask twice for "yes", do.
- Never drafts a comment that promises specifics you haven't verified
  (file names, function signatures, test counts).
- Never posts more than one comment per `/gssoc-ops engage` invocation.
- Never edits or deletes a previously posted comment.
