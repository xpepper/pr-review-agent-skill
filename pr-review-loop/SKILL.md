---
name: pr-review-loop
description: Use when addressing open PR review comments from any reviewer (human or bot). Runs an in-session loop by default; on an explicit `--handoff` request, completes one unit of work per session and stops so the user starts the next. When an external shell loop should drive the sessions instead of the user, use ralph-wiggum-loop.
license: MIT
compatibility: Requires gh CLI or any other tool to interact with GitHub. PR branch must be checked out locally.
metadata:
  author: Pietro Di Bello
  version: "1.12.0"
allowed-tools: Bash
---

# PR Review Loop

## Purpose

Address all open PR review comments one at a time using an opinionated, resumable workflow. Works with comments from any reviewer (human or bot).

## Typical invocations

Users trigger this skill with prompts like:

- "Address all open review comments on this PR"
- "Work through the code review feedback on PR #42"
- "Fix the review comments left by @alice on this pull request"
- "Use pr-review-loop on PR #123"

## Prerequisites

- `gh` CLI (preferred). If unavailable, fall back to any tool available to interact with GitHub.
- The PR branch must be checked out locally.
- `{tmp}` in the commands below is the directory for temporary files: the session's scratch directory when the harness provides one, otherwise `/tmp`.

## Mode selection

Use **normal mode** unless the user explicitly requests handoff mode with
`/pr-review-loop --handoff` or equivalent wording such as "continue the PR
review in handoff mode."

- **Handoff mode:** Read and follow
  [references/handoff-mode.md](references/handoff-mode.md) instead of the
  process below. Handoff mode is experimental and intentionally stops after one
  clearly named scope so the user can start a fresh session.
- **Normal mode:** Follow the existing process below unchanged. If
  `.pr-review/HANDOFF.md` exists, warn once that normal mode may make its state
  stale, then ignore the file. Do not read, update, or delete it.

Never infer handoff mode merely from the presence of the handoff file. The user
must select it explicitly in every fresh session.

## Process

### Step 1 — Pre-flight

Inspect the project for safeguard conventions by checking these files (if they exist):
- `CLAUDE.md`, `AGENTS.md`
- `Makefile`
- `.github/workflows/`
- `README.md`

Identify all required safeguards (tests, compilation, linting, formatting, etc.).
Run all of them. If any fail, stop immediately and report — do not proceed on a broken baseline.

**Offer to skip the baseline when CI is already green.** Before running the safeguards, check:

```bash
gh pr view --json headRefOid,statusCheckRollup --jq '{head: .headRefOid, checks: (.statusCheckRollup | length), green: ((.statusCheckRollup | length) > 0 and all(.statusCheckRollup[]; (.conclusion // .state) as $r | ($r == "SUCCESS" or $r == "NEUTRAL" or $r == "SKIPPED")))}'
git rev-parse HEAD
git status --porcelain
```

Offer the skip only when all of these hold: `green` is `true`, `head` equals local `HEAD`, and the worktree is clean. A pending, failed, or cancelled check, a missing PR, or a different commit means no offer: run the baseline as above.

When the conditions hold, ask the user one yes/no question before running anything (use the harness question tool if there is one, as in Step 5). State the commit and number of passing checks, and name any safeguard found above that `.github/workflows/` does not appear to run. Offer "Skip the baseline (Recommended)" first and "Run the baseline" second. Never skip without the user's answer.

Skipping replaces only this upfront run. The per-fix safeguard runs in Step 6b and 6d still apply.

### Step 2 — Get Current PR Number and Basic Info

```bash
# Get current PR details
gh pr status

# View PR with all comments
gh pr view
```

### Step 3 — Collect All Unresolved PR Feedback

GitHub surfaces reviewer feedback in two distinct forms — both must be collected:

| Type | Where it lives | Has "resolve"? |
|------|---------------|----------------|
| **Review threads** | Inline comments anchored to a file/line, submitted as part of a review | Yes — `resolveReviewThread` mutation |
| **Issue comments** | Regular PR conversation comments (e.g. a summary review posted as a top-level comment) | No — reply serves as closure |

**Fetch review threads** (keep only unresolved ones):
```bash
gh api graphql -f query='
query($owner:String!, $name:String!, $number:Int!) {
  repository(owner:$owner, name:$name) {
    pullRequest(number:$number) {
      reviewThreads(first:100) {
        nodes {
          id
          isResolved
          path
          diffSide
          startLine
          line
          comments(first:20) {
            nodes {
              id
              databaseId
              author { login }
              body
              createdAt
              replyTo { databaseId }
            }
          }
        }
      }
    }
  }
}' -f owner='{owner}' -f name='{repo}' -F number={pr_number} \
  | jq '.data.repository.pullRequest.reviewThreads.nodes | map(select(.isResolved == false)) | map(. + {type: "review-thread"})'
```

**Fetch issue comments** (top-level PR conversation comments):
```bash
gh api repos/{owner}/{repo}/issues/{pr_number}/comments \
  | jq '[.[] | {id: .id, author: .user.login, body: .body, created_at: .created_at, type: "issue-comment"}]'
```

> Before triaging, filter out the status notifications that bots post, and the bot summaries that contain no request or claim to assess, but keep their substantive review comments. Also filter out the comments by the PR author that are not reviewer feedback, such as replies and non-review notes. A review that the PR author's account posts, for example from a review agent, is reviewer feedback: keep it. The `author` field cannot tell the two apart, because both come from the same account. In a review thread, use `replyTo`: a comment by the PR author with no `replyTo` value starts the thread, and its body tells whether it is a review or a non-review note (for example, the author explaining a choice to reviewers). One with a `replyTo` value is a reply. Filtering out a reply means that it does not become a triage item of its own. Keep it in its thread, because triage reads the whole thread, including a question that the loop already asked (Step 6c) and any answer to it. Issue comments have no such field, so judge them from the body. This loop also posts under the PR author's account, so on a resume, drop its own issue comments: the summary that starts with `### PR Review Loop: Summary` (Step 9; earlier versions of this skill posted it as `## PR Review Loop — Summary`), and each reply that quotes an earlier comment (Step 6f). Drop the comment that the reply quotes as well, because the loop has already handled it.

Triage items from both lists. Track which type each item is — it affects how you reply (Step 6f) and close (Step 6g).

### Step 4 — Triage
Read [the triage guide](references/triage-guide.md) for the specific classification framework and examples. If the guide is not available, use the MUST_FIX / SHOULD_FIX / PARK / OUT_OF_SCOPE / NEEDS_CLARIFICATION classification with your own judgment (see definitions below).

Classify every unresolved comment as: MUST_FIX, SHOULD_FIX, PARK, OUT_OF_SCOPE, or NEEDS_CLARIFICATION.

Triage all comments before acting on any.

**Check whether the flagged code is pre-existing.** For each review thread on the `RIGHT` side of the diff with a `path` and a non-null `line`, find the commits that last touched every line from `startLine` to `line` (use `line` for both when `startLine` is null), and check whether all of them are already on the base branch:

```bash
base=$(gh pr view {pr_number} --json baseRefName --jq '.baseRefName')
git fetch origin "$base"
result=unknown
for c in $(git blame -L {startLine},{line} --porcelain HEAD -- "{path}" | grep -E '^[0-9a-f]{40} ' | cut -d' ' -f1 | sort -u); do
  [ "$result" = unknown ] && result=pre-existing
  git merge-base --is-ancestor "$c" "origin/$base" || result=introduced
done
echo "$result"
```

A range that mixes new and old lines counts as introduced. The check prints `unknown` when `git blame` finds no commits, usually because the path or the line range is wrong (`git blame` then prints a `fatal:` line that says why). Triage an `unknown` comment as usual, never as a pre-existing PARK.

If the code is pre-existing and the concern is valid, classify the comment as PARK: fixing old code in this PR widens its scope, and later review rounds keep finding more of it. If the concern does not hold, classify it as OUT_OF_SCOPE as usual, with no follow-up issue. The exception is when the PR's own change makes the problem worse or newly reachable (for example, a new caller of an old buggy function). In that case, triage the comment as usual. Skip the check for issue comments, for threads on the `LEFT` side (there `line` refers to the base file, not HEAD), and for threads whose `line` is null (outdated).

**Look for other instances of the same problem.** For each comment that you classify MUST_FIX or SHOULD_FIX, search the lines that this PR adds or changes (`git diff origin/<base>...HEAD`) for other places with the same problem, and note their `file:line`. Fixing them together with the flagged line saves the reviewer from flagging each one in a later round. Leave out places in code that the PR did not touch: they are pre-existing. If the check above did not run, for example because every comment is an issue comment, first look up and fetch `<base>` with that check's first two commands.

If a comment is non-actionable/no-op (e.g. acknowledgment, praise, emoji-only), classify as OUT_OF_SCOPE. Its short acknowledgment reply and resolution happen during processing (Step 6), after the triage is approved — not now.

If a comment's intent is genuinely ambiguous — multiple interpretations exist and each would lead to a meaningfully different change — classify as NEEDS_CLARIFICATION rather than guessing.

If Perplexity or other research tools are available and a comment requires external knowledge to classify (e.g., library idioms, language conventions), use them to inform your decision.

### Step 5 — Present triage and wait for go-ahead

**Stop here. Do not start processing until the user approves the triage.**

After classifying every comment, present the full triage to the user and wait for their go-ahead. Until the user responds, do **not** touch code, create plan files, post replies, or resolve anything.

Present a compact table, one row per unresolved comment:

| # | Ref | Class | Rationale |
|---|-----|-------|-----------|
| 1 | @author `file:line` (review thread) or short excerpt (issue comment) | MUST_FIX (`<type>`) / SHOULD_FIX (`<type>`) / PARK / OUT_OF_SCOPE / NEEDS_CLARIFICATION | one line, grounded in the codebase conventions / agent guidelines found in Step 1 |

The rationale is where feedback is challenged rather than blindly accepted: show each comment as accepted, adapted, or pushed back on, with a reason tied to the project's conventions. The shared goal is the highest-quality merge — hold the feedback in high regard, but do not implement a suggestion that conflicts with the project's established conventions without saying so here.

For every MUST_FIX and SHOULD_FIX row, include the Conventional Commit type you expect to use (`feat`, `fix`, `refactor`, `test`, `refactor(test)`, `docs`, and so on, with a scope when repository conventions use one), for example SHOULD_FIX (`refactor(test)`). Leave the commit type out on rows that recommend no code change (PARK, OUT_OF_SCOPE, NEEDS_CLARIFICATION). The type is provisional: if the finished change in Step 6e needs a different one, say so.

For a comment with a ` ```suggestion ` block, say in the rationale whether the fix applies the suggestion as written, adapts it, or rejects it, and why (e.g. "adapts the suggestion: it calls `foo()`, which this module does not import").

For a row parked because the code is pre-existing, say so in the rationale and state that a follow-up issue will be opened (e.g. "pre-existing on main since abc1234, will open a follow-up issue"). Approving the row approves opening that issue. For a row where the check printed `unknown`, say so in the rationale (e.g. "pre-existing check returned unknown: `git blame` found no such path"), so the user can see that the row was triaged without it.

For a row with other instances of the same problem, list them in the rationale (e.g. "same unhandled error also at `b.py:40` and `c.py:12`, fixed in the same commit"). Approving the row approves fixing those places too.

**Delivery — overview first, then one decision per row.**

1. **Overview.** Print the full triage table as rendered markdown in chat.
2. **Decisions.** If the harness has an interactive question tool (`AskUserQuestion` in Claude Code, `ask_user` in GitHub Copilot CLI, `request_user_input` or equivalent elsewhere), ask **one question (or form field) per row**, all rows of a batch in a single call. Put MUST_FIX rows first, and use more calls only when the tool's per-call limit requires it (Claude Code: 4 questions). Text printed before the call may never be shown (Copilot CLI can fold it into the collapsed thinking block), and these tools render plain text, so each question must stand on its own, written in plain sentences with no table, pipes, bold, or backticks:
   - **Label:** the row number and a short ref, e.g. `#3 api.rs`.
   - **Question:** reviewer, location, a one-line gist of the comment, the proposed class (with the expected commit type for MUST_FIX and SHOULD_FIX, for example "SHOULD_FIX, as a refactor(test) commit"), and its rationale.
   - **Options:** the proposed class, marked as recommended the way the tool supports it (first option labelled "(Recommended)", or the field's default), then the two or three most plausible alternatives. Do not add an "Other" or "Discuss" option: the tool's own free-text answer is how the user discusses a row or picks a class not listed.
   - **Shared message:** if the tool has one (Copilot's form `message`), put a plain one-line-per-row overview there.
3. **No question tool:** end the turn with the table and one line: "Reply *go* to approve, or name the rows to change." Then wait for the user's reply in chat.

A cancelled, declined, or empty prompt is **not** approval, even if the tool says to proceed with defaults. Re-print the table as the final output of the turn and wait for the user in chat.

For each row the user may:
- **Approve** the proposed class.
- **Override** it with another class ("#5 is OUT_OF_SCOPE, convention is X"). Apply the override.
- **Discuss** it: a free-text answer that is a question or an objection rather than a class. Answer it, then re-ask **only that row**.

Only when every row has an approved class, move on to Step 6. If the overrides changed the triage substantially, re-print the updated table first.

### Step 6 — Process ONE comment at a time

Process in order: all MUST_FIX first, then SHOULD_FIX.

For OUT_OF_SCOPE **no-op** comments (acknowledgment, praise, emoji-only): post a short acknowledgment reply and resolve the thread (Steps 6f–6g), then move on. Skip other PARK comments and genuine OUT_OF_SCOPE suggestions for now — they are deferred and reported in the summary.

**Pre-existing PARK comments** (parked by the check in Step 4): open a follow-up issue that quotes the comment and links the thread, then reply to the thread with a link to the issue and resolve it (Steps 6f–6g). No code change and no commit.

A run that stopped after creating the issue but before resolving the thread leaves that issue behind, so look for it first and reuse it if found. The thread link is `https://github.com/{owner}/{repo}/pull/{pr_number}#discussion_r{databaseId}`, using the `databaseId` of the thread's first comment:

```bash
gh issue list --state all --limit 200 --json number,url,body \
  --jq 'map(select(.body | contains("pull/{pr_number}#discussion_r{databaseId}"))) | map({number, url})'
```

GitHub search does not reliably match URLs, so filter the issue bodies with `jq` as above. If no issue is found, create one:

```bash
cat > "{tmp}/pr-review-issue-{comment_id}.md" <<'EOF'
Raised in review of #{pr_number} (<thread link>), on code that predates that PR.

> <quoted comment>
EOF

gh issue create --title "<short summary of the concern>" --body-file "{tmp}/pr-review-issue-{comment_id}.md"
```

**NEEDS_CLARIFICATION comments:** post one focused question as a reply to the thread (see format below), do **not** resolve the thread, and move on to the next comment. Do not implement anything.

**Cascading comments:** When multiple comments form a cascade (e.g., changing a trait signature requires updating all impls, callers, and tests), group them into a single commit referencing all comment IDs. Implement the full cascade atomically — applying any single comment without the others would leave the code in an inconsistent state.

For each comment (or group of cascading comments):

**6a. Assess complexity**

Is this trivial (e.g., rename a function, fix a typo, adjust formatting)?
- Yes → fix directly, no plan needed
- No → create a plan file at `.pr-review/plan-<comment-id>.md` before touching any code

The plan file must describe:
- What the comment is asking for
- The approach to fix it
- Files that will be changed

**6b. Run safeguards**

Run all safeguards identified in Step 1. They must all pass before you touch any code.
If they fail, stop and report.

**6c. Fix, park, or ask for clarification**

- Fix: implement the change, together with the other instances of the same problem that the approved triage listed for this comment, in the same commit. List those places in the reply (Step 6f). If you find another instance that the triage did not list, do not fix it: mention it in the reply and under "Parked" in the final summary (Step 9). If another comment in this triage flags one of the places that you fixed, it needs no further change: reply to it with a link to this commit and resolve it.
- Fix with adaptation: if the reviewer's suggestion is directionally right but the exact code won't compile or is otherwise infeasible, implement the closest working alternative. Document the constraint in your reply (Step 6f) so the reviewer understands why the implementation differs from their suggestion.
- Park (if you discover mid-fix that it should be parked): write reasoning, revert any partial changes, no commit
- Ask for clarification (if you discover mid-assessment that the intent is genuinely ambiguous): post one focused question to the thread (see below), do not resolve, no commit, move on

**Clarification question format (for NEEDS_CLARIFICATION or mid-assessment uncertainty):**

```bash
cat > "{tmp}/pr-review-reply-{comment_id}.md" <<'EOF'
Thanks for the feedback! Before I make a change, I want to make sure I understand what you're after:

<one specific, focused question — e.g. "Did you mean to rename this everywhere, or just at the call site?" or "Would you prefer approach A (…) or approach B (…)?">
EOF

jq -n --rawfile body "{tmp}/pr-review-reply-{comment_id}.md" '{body:$body}' > "{tmp}/pr-review-reply-{comment_id}.json"

gh api repos/{owner}/{repo}/pulls/{pull_number}/comments/{comment_id}/replies \
  --input "{tmp}/pr-review-reply-{comment_id}.json"
```

Ask exactly **one** question. Do not list alternatives unless directly needed to frame the question. Leave the thread unresolved so the reviewer's answer re-surfaces it.

**6d. Run safeguards again**

Run all safeguards. They must all pass.
If they fail, fix the regression before moving on — do not skip this step.

**6e. Commit and push**

Each comment gets its own focused commit. Reference the comment author in the message body. If the finished change needs a different commit type than the provisional one from Step 5, say so.

```bash
git add <changed files>
git commit -m "<conventional commit message describing the fix>

Addresses PR comment from @<reviewer>."
git push
```

Example commit flow across multiple comments:
```bash
# Comment 1: Add missing documentation
git commit -m "docs: add module-level documentation for MetricsRecorder

Addresses PR comment from @reviewer about missing module docs."
git push

# Comment 2: Use Duration instead of i64
git commit -m "refactor: use Duration type for timing parameters

Addresses PR comment from @reviewer - improves type safety."
git push
```

**6f. Reply to the PR comment**

Post a reply explaining:
- What was done (for fixes: reference the commit)
- Why it was parked (for deferred items)
- Why it was rejected (for out-of-scope items)

The reply mechanism differs by comment type:

**For review thread comments** (inline, anchored to a file/line):
```bash
cat > "{tmp}/pr-review-reply-{comment_id}.md" <<'EOF'
<reply text>
EOF

jq -n --rawfile body "{tmp}/pr-review-reply-{comment_id}.md" '{body:$body}' > "{tmp}/pr-review-reply-{comment_id}.json"

# POST the reply and capture the response — do NOT run this twice
gh api repos/{owner}/{repo}/pulls/{pull_number}/comments/{comment_id}/replies \
  --input "{tmp}/pr-review-reply-{comment_id}.json" > "{tmp}/pr-review-reply-{comment_id}-response.json"
```

**For issue comments** (top-level PR conversation comments):
```bash
cat > "{tmp}/pr-review-reply-{comment_id}.md" <<'EOF'
<reply text — quote or reference the original comment so context is clear>
EOF

jq -n --rawfile body "{tmp}/pr-review-reply-{comment_id}.md" '{body:$body}' > "{tmp}/pr-review-reply-{comment_id}.json"

gh api repos/{owner}/{repo}/issues/{pr_number}/comments \
  --input "{tmp}/pr-review-reply-{comment_id}.json" > "{tmp}/pr-review-reply-{comment_id}-response.json"
```

> Note: this creates a new top-level comment in the PR conversation. It is not threaded under the original — quoting the relevant excerpt is how context is preserved.

**6f.1 Verify reply body**

Immediately verify what was posted using a **GET** with the ID from the POST response (never re-run the POST to verify — that creates a duplicate):

For review thread replies:
```bash
NEW_REPLY_ID=$(jq '.id' "{tmp}/pr-review-reply-{comment_id}-response.json")
gh api repos/{owner}/{repo}/pulls/comments/$NEW_REPLY_ID | jq '{id, body, html_url}'
```

For issue comment replies:
```bash
NEW_COMMENT_ID=$(jq '.id' "{tmp}/pr-review-reply-{comment_id}-response.json")
gh api repos/{owner}/{repo}/issues/comments/$NEW_COMMENT_ID | jq '{id, body, html_url}'
```

**6g. Resolve the comment**

**For review thread comments** — mark as resolved on GitHub.

First, find the thread ID for the comment:
```bash
gh api graphql -f query='
query {
  repository(owner: "{owner}", name: "{repo}") {
    pullRequest(number: {pr_number}) {
      reviewThreads(first: 50) {
        nodes {
          id
          isResolved
          comments(first: 1) { nodes { body } }
        }
      }
    }
  }
}'
```

Then resolve the thread:
```bash
gh api graphql -f query='
mutation {
  resolveReviewThread(input: {threadId: "{thread_id}"}) {
    thread { id isResolved }
  }
}'
```

Verify resolution:
```bash
gh api graphql -f query='
query {
  node(id: "{thread_id}") {
    ... on PullRequestReviewThread {
      id
      isResolved
    }
  }
}'
```

**For issue comments** — there is no "resolve" mechanism. The reply posted in Step 6f is the closure signal. Note it in the Step 9 summary.

**6h. Delete plan file**

If a plan file was created, delete it:
```bash
rm .pr-review/plan-<comment-id>.md
```

### Step 7 — Stop condition for the processing loop

Stop when no MUST_FIX or SHOULD_FIX comments remain.

If you prefer to batch-resolve all threads at once rather than one by one, you can do so here:
```bash
gh api graphql -f query='
query {
  repository(owner: "{owner}", name: "{repo}") {
    pullRequest(number: {pr_number}) {
      reviewThreads(first: 50) {
        nodes { id isResolved comments(first: 1) { nodes { body } } }
      }
    }
  }
}' | jq -r '.data.repository.pullRequest.reviewThreads.nodes[] | select(.isResolved == false) | .id' \
  | while read thread_id; do
    gh api graphql -f query="mutation { resolveReviewThread(input: {threadId: \"$thread_id\"}) { thread { id } } }"
  done
```

### Step 8 — Check for PR body drift

Before posting the summary, check whether the PR's commits have drifted its scope away from what the body claims. Compare against the PR's base branch rather than this run's starting point — the body should describe the whole PR, and the base branch is recoverable on a fresh-context resume.

```bash
# The PR's base branch (e.g. main)
base=$(gh pr view {pr_number} --json baseRefName --jq '.baseRefName')

# All commits the PR adds on top of its base
git log "origin/$base..HEAD" --oneline

# The current PR body
gh pr view {pr_number} --json body --jq '.body'
```

**Drift** = the body would now mislead a reader about what the PR contains: added or removed behaviour, a changed approach, or scope the body does not mention.

**Not drift** = pure bug-fix tweaks that do not change the PR's stated intent. Do not churn the body needlessly.

If drift is detected, update the PR body, preserving the parts that are still accurate:

```bash
cat > "{tmp}/pr-body.md" <<'EOF'
<updated PR body>
EOF

gh pr edit {pr_number} --body-file "{tmp}/pr-body.md"
```

Record the update in the Step 9 summary (an "Updated PR body to reflect …" line). This was already sanctioned by the triage approval in Step 5 and is surfaced in the summary, so no separate confirmation is needed.

### Step 9 — Summary

Post a final comment on the PR summarising:

```
### PR Review Loop: Summary

<details>
<summary><strong>{n} fixed</strong></summary>

- [commit abc1234] Renamed `foo` to `bar` (comment by @alice)
- ...

</details>

<details>
<summary><strong>{n} parked</strong></summary>

- Refactor of X module deferred: tracked in #<issue> (comment by @bob)
- ...

</details>

<details>
<summary><strong>{n} rejected</strong></summary>

- Suggestion to use Y rejected: project convention is Z (comment by @carol)
- ...

</details>

<details>
<summary><strong>{n} awaiting clarification</strong></summary>

- Asked @alice: "Did you mean to rename this everywhere, or just at the call site?" (thread left open)
- ...

</details>

<details>
<summary><strong>PR body updated</strong></summary>

- Updated PR body to reflect <what changed>

</details>
```

Omit any section that has no entries; omit "PR body updated" when Step 8 found no drift. Each section is a `<details>` block, which GitHub shows collapsed, so a reader sees only the counts until they expand one. Keep the blank line after `</summary>`: without it, GitHub shows the list as raw text.

Use a body file to avoid shell interpolation:
```bash
cat > "{tmp}/pr-review-summary.md" <<'EOF'
<summary text>
EOF

gh pr comment {pr_number} --body-file "{tmp}/pr-review-summary.md"
```

Then verify the posted summary body:
```bash
gh pr view {pr_number} --comments
```

## Resumability

This skill is designed to be interrupted and restarted in a fresh context at any point.

On startup:
1. Run pre-flight (Step 1)
2. Re-fetch both review threads and issue comments from GitHub (Step 3) — already-resolved threads won't appear; for issue comments, look for a comment posted *after* the original whose body quotes the original or follows the reply template. This is best-effort and inherently less reliable than the auto-filtered `isResolved` mechanism — if uncertain, re-reading the reply is safer than skipping it
3. Check for an existing `.pr-review/plan-*.md` file — if found, you are mid-fix on that comment; continue from Step 6b
4. If the previous run was interrupted, verify the latest issue/comment bodies and thread states before continuing (to catch partially posted or malformed remote writes)
5. Triage remaining comments and continue

The triage approval gate (Step 5) is conversational state and is not persisted. On a fresh-context resume the gate is presented again before processing — re-prompting is safe because every fix is committed and pushed before moving on, so no work is lost.

This means no progress is ever lost. Each fix is committed and pushed before moving on.

## State Directory

`.pr-review/` at the repo root (gitignored by the project).
- `plan-<comment-id>.md` — plan for the comment currently in progress (deleted after resolution)

## Do Not

- Start processing comments before the user has approved the triage (Step 5)
- Bundle all PR feedback into one large commit
- Make multiple unrelated changes in a single commit
- Push all changes at once without intermediate commits
- Leave comments unresolved after addressing them
