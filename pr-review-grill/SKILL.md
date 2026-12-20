---
name: pr-review-grill
description: Use when addressing open pull-request review comments and the user wants to discuss, challenge, and decide each comment one at a time, applying the decisions as each one is made or in one batch at the end. Trigger for requests to grill review feedback, walk through comments individually, debate whether comments are valid, or work through PR feedback collaboratively. Do not use this skill for fast batch triage; use pr-review-loop instead.
license: MIT
compatibility: Requires gh CLI or another GitHub client, jq, and the PR branch checked out locally.
metadata:
  author: Pietro Di Bello
  version: "0.7.0"
allowed-tools: Bash
---

# PR Review Grill

## Purpose

Address open PR review comments through an evidence-led conversation. Discuss one
comment at a time, test its premises against the codebase and project
conventions, and do not move to the next comment until the user and agent agree
on the classification and intended action.

This is deliberately slower than `pr-review-loop`. The value is judgment:
review feedback is treated as a claim to examine, not an instruction to accept
blindly. User corrections about domain facts, project conventions, or intended
scope are first-class evidence and must update the assessment.

## Non-negotiable boundaries

- Complete pre-flight before changing code or posting remote replies.
- Collect both unresolved review threads and top-level issue comments.
- Do not discard substantive inline comments merely because their author is a
  bot. Ignore only automated summaries, notifications, and non-actionable
  acknowledgments.
- Discuss exactly one comment or confirmed cascade at a time.
- Persist the decision immediately after each discussion.
- Act only on recorded decisions. In `apply-as-decided` mode (the default),
  process each item right after its decision is recorded. In `batch` mode,
  edit code, create plans, reply, resolve, commit, and push only after every
  feedback item has a recorded decision and the user gives final approval. See
  [Processing mode](#processing-mode).
- Never turn an unresolved premise into a silent assumption. State the premise,
  show the evidence, and invite correction.
- Never use `git reset --hard`, `git checkout --`, or other destructive commands.
- Do not revert changes that predate this run.

## Prerequisites

- `gh` CLI is preferred.
- The PR branch must be checked out locally.
- The repository's documented safeguards must be discoverable and runnable.
- The `.pr-review/` directory must be gitignored before writing persistent
  triage state. If it is not ignored, ask the user before creating state there.

## State and resumability

Use `.pr-review/triage.json` as the durable ledger. See
[references/triage-state.md](references/triage-state.md) for the schema.

Write state after:

- feedback collection;
- selecting the current item;
- every user correction;
- every classification or action decision;
- every processing-mode choice or switch;
- final triage approval;
- every commit, reply, and resolution.

The state is local workflow data, not a replacement for GitHub. On resume,
re-fetch GitHub feedback and compare it with the ledger. Preserve prior
decisions, but verify remote replies, thread resolution, branch commits, and
the current PR body before continuing.

## Process

### 1. Pre-flight

Inspect the project for safeguards in files that exist:

- `CLAUDE.md`
- `AGENTS.md`
- `Makefile` or `Makefile.toml`
- `.github/workflows/`
- `README.md`

Identify required formatting, linting, compilation, tests, dependency checks,
and workspace-specific commands. Run the documented baseline safeguards before
touching application code. If the baseline fails, stop and report the failure;
do not use review feedback as an excuse to work on a broken baseline.

Offer to skip the baseline when CI is already green. Before running it, check:

```bash
gh pr view --json headRefOid,statusCheckRollup --jq '{head: .headRefOid, checks: (.statusCheckRollup | length), green: ((.statusCheckRollup | length) > 0 and all(.statusCheckRollup[]; (.conclusion // .state) as $r | ($r == "SUCCESS" or $r == "NEUTRAL" or $r == "SKIPPED")))}'
git rev-parse HEAD
git status --porcelain
```

Offer the skip only when `green` is `true`, `head` equals local `HEAD`, and the
worktree is clean. A pending, failed, or cancelled check, a missing PR, or a
different commit means no offer: run the baseline.

When the conditions hold, ask the user one yes/no question before running
anything, using the harness question tool if there is one. State the commit
and number of passing checks, and name any discovered safeguard that
`.github/workflows/` does not appear to run. Offer "Skip the baseline
(Recommended)" first and "Run the baseline" second. Never skip without the
user's answer. Skipping replaces only this upfront run; the safeguard runs
before and after each fix still apply.

Documentation-only changes may be exempt when the repository explicitly says
so, but follow the repository's rule rather than assuming an exemption.

### 2. Identify the PR

Run:

```bash
gh pr status
gh pr view
```

Confirm the current branch is the PR head. Record owner, repository, PR number,
base branch, head branch, author, title, and current body in the state ledger.

### 3. Collect all unresolved feedback

Collect both review threads and issue comments. Review threads have a resolve
operation; issue comments do not.

For review threads, fetch at least:

- thread ID and resolution state;
- path, line, and start line;
- every comment in the thread;
- author, database ID, body, creation time, and reply relationship.

For issue comments, fetch:

- comment ID;
- author;
- body;
- creation time.

Filter out comments authored by the PR author when they are not reviewer
feedback. Keep substantive comments from automated reviewers. Filter only
obvious bot summaries, status notifications, duplicate acknowledgments, and
emoji-only comments when they do not contain a request or claim to assess.

Normalize each item with a stable key:

- `review-thread:<thread-id>` for inline threads;
- `issue-comment:<comment-id>` for top-level comments.

Keep the original remote IDs. They are required later for replies and
resolution.

### 4. Prepare the discussion queue

Create or load `.pr-review/triage.json`. Re-fetching after an interruption must
not reset items whose decisions are already recorded.

Group comments only when they are clearly one cascade or the same underlying
issue. Do not group merely because they touch the same file. A grouping must be
shown to the user and confirmed before it is treated as one decision.

Order the queue as:

1. blocking correctness, security, data-isolation, or explicit merge blockers;
2. worthwhile non-blocking improvements;
3. valid deferred concerns;
4. suggestions that may be rejected;
5. genuinely ambiguous items.

This is an initial discussion order, not a pre-classification. The user may
change it.

#### Processing mode

Before the first evidence card, ask the user once which mode to use and record
it as `mode` in the ledger:

- `apply-as-decided` (default): after each decision is recorded, process that
  item immediately (step 8 for that item only), then present the next card.
- `batch`: discuss and decide every item, get final approval (step 7), then
  process everything (step 8).

The user may switch mode at any point, for example "apply the decisions so far
right away". Record the switch, process every decided but unprocessed item, and
continue in the new mode.

In `apply-as-decided` mode the user may also **hold** an item: commit it
locally, then stop and wait for their review before pushing, replying, or
resolving. Record `pushed: false` until they release it.

### 5. Grill one item at a time

Before each evidence card, re-fetch unresolved review threads and issue
comments (one GraphQL call) and diff them against the ledger. Append any new
item to the queue, mark it `(new)` in its card header, and update `<total>`.
Feedback often arrives while the grill is running.

For the current item, present an evidence card and then stop for the user's
response. Do not show a batch triage table before the individual discussions.

Use this structure:

```markdown
### Comment <n>/<total> — <author> `<path>:<line>`

**Feedback**
> <short quotation or faithful summary>

**Code and convention evidence**
- <relevant implementation fact>
- <relevant test, schema, documentation, or project convention>

**Premise check**
<State the assumption the comment depends on. Say whether it is verified,
unsupported, or contradicted. Include uncertainty explicitly.>

**Provisional assessment:** `<CLASSIFICATION>`[, as a `<type>` commit]
<Explain the strongest argument against the classification. If the comment has
a ```suggestion block, say whether to apply it as written, adapt it, or reject
it, and why.>

**Decision**
<Ask for the user's classification or the one fact needed to decide it.>
```

On every `MUST_FIX` and `SHOULD_FIX` card, include the Conventional Commit type
you expect to use (`feat`, `fix`, `refactor`, `test`, `refactor(test)`, `docs`,
and so on, with a scope when repository conventions use one), for example:

> **Provisional assessment:** `SHOULD_FIX`, as a `refactor(test)` commit

Leave the commit type out on cards that recommend no code change (`PARK`,
`OUT_OF_SCOPE`, `NEEDS_CLARIFICATION`). The type is provisional: if the
finished change in step 8 needs a different one, say so.

In `apply-as-decided` mode, settle the remote action in the same `**Decision**`
block so parking or rejecting a comment finishes in one turn:

- On a `PARK` or `OUT_OF_SCOPE` card, state the default (`leave-open`, and no
  follow-up issue for `PARK`) and ask the user to confirm or change it
  (`reply-and-resolve`, `reply-and-leave-open`, `leave-open`, or `none`; plus
  whether to create a follow-up issue for `PARK`) alongside the classification.
- On a `MUST_FIX` or `SHOULD_FIX` card, add one line stating that if the user
  overrides to `PARK` or `OUT_OF_SCOPE`, the defaults are `leave-open` and no
  follow-up issue for `PARK`, and inviting them to pick a different action
  (`reply-and-resolve`, `reply-and-leave-open`, `none`, or a follow-up issue)
  in the same reply.
- On issue comments, offer only reply or no-reply options because issue
  comments have no resolve operation.

Confirming the card accepts the stated defaults; overriding to `PARK` or
`OUT_OF_SCOPE` without naming a remote action applies them. This counts as the
single focused decision question for the turn.

The assessment should challenge both sides:

- Could the reviewer be identifying a real correctness, security, or data
  contract problem?
- Is the concern based on a false premise, a different scope, or a convention
  the repository intentionally does not follow?
- Does the requested change alter a public API or architecture enough to need
  team discussion?
- Is the concern already handled by a stronger invariant elsewhere?
- Can the proposed fix be made safely within this PR?

#### Bounded discussion loop

The default mode is bounded, not adversarial. Continue the current item until:

- the user confirms or corrects the premise;
- the classification is explicit;
- the intended action is explicit; and
- any implementation preference or deferral reason is recorded.

If the user challenges a premise, update the evidence and reassess instead of
defending the original recommendation. If the user supplies a durable
codebase/domain fact, record it in the triage state and use it for later items.

Ask at most one focused question per turn. Do not ask a generic "what do you
think?" when a concrete choice or missing fact is available. Do not advance to
the next item while the current one has multiple materially different
interpretations.

### 6. Record the decision

Every item or confirmed cascade must record:

- classification;
- rationale grounded in evidence;
- whether the feedback is accepted, adapted, parked, rejected, or awaiting
  clarification;
- implementation notes (including the expected commit type for fixes) or the
  reason no implementation is planned;
- remote action, if any;
- comment IDs and grouped item keys.

Use these classifications from
[references/triage-guide.md](references/triage-guide.md):

- `MUST_FIX`
- `SHOULD_FIX`
- `PARK`
- `OUT_OF_SCOPE`
- `NEEDS_CLARIFICATION`

Do not use `NEEDS_CLARIFICATION` merely to avoid difficult work. Use it only
when choosing an interpretation without the reviewer's answer risks a
meaningfully different change.

After recording a decision, show a one-line confirmation. In
`apply-as-decided` mode, process the item now (step 8), then move to the next
item. Repeat the evidence-card discussion for every unresolved item.

A later decision can settle an earlier parked or clarification item, for
example when a new comment proposes the fix the parked thread was waiting for.
Treat the two as one cascade: reopen the earlier entry, record the shared
decision on both, and reply on both threads.

### 7. Final triage approval

In `apply-as-decided` mode, nothing is left to approve: show the completed
ledger as a recap, release any held items the user approves, and continue at
step 9.

In `batch` mode, when every item has a decision, present the completed ledger
in a compact table.
Include any user overrides and confirmed cascades.

Stop and ask for explicit approval before processing. Until approval:

- do not edit files;
- do not create plan files;
- do not post replies;
- do not resolve threads;
- do not commit or push.

If the user changes a decision, update the ledger and re-present only the
affected entry unless the change alters the overall processing order.

### 8. Process approved decisions

In `batch` mode, process `MUST_FIX` first, then `SHOULD_FIX`. In
`apply-as-decided` mode, process in discussion order, one item per decision.
Either way, process cascades atomically, with one focused commit per cascade.
`PARK`, `OUT_OF_SCOPE`, and `NEEDS_CLARIFICATION` items follow the action
recorded during discussion.

#### Fixes

For each fix:

1. Assess complexity. Trivial edits need no plan; non-trivial edits need
   `.pr-review/plan-<comment-id>.md` before code changes.
2. Run the required safeguards before editing.
3. Implement the smallest complete fix, including tests and documentation
   directly required by the change.
4. Run the safeguards again and fix regressions before continuing.
5. Commit one focused change with a Conventional Commit subject and a body
   naming the reviewer. If the finished change needs a different commit type
   than the provisional one from step 5, say so.
6. Push the commit, unless the user is holding the item for review.
7. Reply to the original comment, explaining what changed, any adaptation, and
   the commit.
8. Verify the posted reply with a GET using the response ID. Never re-POST to
   verify.
9. Resolve the review thread only after the reply is verified. Issue comments
   have no resolve operation; the verified reply is their closure signal.
10. Update the ledger and delete the plan file.

Use body files for GitHub replies and PR comments. Do not rely on inline shell
strings for Markdown containing quotes, backticks, or special characters.

#### Parked items

Do not implement a parked concern. Record why it is deferred and whether a
follow-up issue is required. Create a follow-up issue only when the user has
approved that action; do not invent issue numbers or silently expand scope.
Leave the original review thread open unless the user explicitly chooses a
different remote action.

#### Out-of-scope items

Do not change code. If the user chose to reply, explain the factual reason and
whether the suggestion conflicts with an established invariant or scope.
Resolve the thread only when the user chose resolution. A genuine rejected
suggestion is different from a no-op acknowledgment; do not force both through
the same response.

#### Clarification items

Post exactly one focused question to the reviewer, leave the thread unresolved,
and record the question in the ledger. Do not implement or resolve the item.

### 9. Check PR body drift

After processing fixes, compare all commits on top of the PR base with the
current PR body:

```bash
base=$(gh pr view <pr-number> --json baseRefName --jq '.baseRefName')
git log "origin/$base..HEAD" --oneline
gh pr view <pr-number> --json body --jq '.body'
```

Update the body only when it would mislead a reader about the complete PR
scope. Do not churn the body for pure bug-fix tweaks.

### 10. Post and verify the summary

Post one final PR comment using a body file:

```markdown
### PR Review Grill: Summary

<details>
<summary><strong>{n} fixed</strong></summary>

- [commit <sha>] <change> (comment by @<reviewer>)

</details>

<details>
<summary><strong>{n} parked</strong></summary>

- <deferred concern and reason> (comment by @<reviewer>)

</details>

<details>
<summary><strong>{n} rejected</strong></summary>

- <reasoned rejection> (comment by @<reviewer>)

</details>

<details>
<summary><strong>{n} awaiting clarification</strong></summary>

- Asked @<reviewer>: "<question>" (thread left open)

</details>

<details>
<summary><strong>PR body updated</strong></summary>

- Updated the body to reflect <scope change>

</details>
```

Omit any section that has no entries; omit "PR body updated" when the body was
not changed. Each section is a `<details>` block, which GitHub shows collapsed,
so a reader sees only the counts until they expand one. Keep the blank line
after `</summary>`: without it, GitHub shows the list as raw text.

Re-fetch feedback once more before posting; any new unresolved item goes back
to step 5 first. Verify the posted summary with
`gh pr view <pr-number> --comments`. Set `phase` to `"complete"` only when you have completed and verified the
confirmed remote action for every item (including any `PARK` or `OUT_OF_SCOPE`
thread that the user chose to resolve), every review thread is resolved, and
every `NEEDS_CLARIFICATION` item has been answered. Otherwise leave `phase` at
`"summary"`.

## Resume behavior

On a fresh invocation:

1. Run pre-flight.
2. Identify the current PR and re-fetch feedback.
3. Load `.pr-review/triage.json`.
4. Verify any prior commit, reply, resolution, and summary remotely.
5. If an item is `discussing`, resume that item rather than silently skipping
   it.
6. If all items are decided but final approval is missing in `batch` mode,
   show the ledger and ask for approval again.
7. If an item is held (`pushed: false`), show its local commit and ask whether
   to release it.
8. If processing is in progress, continue at the first unverified action.

Never infer that a remote write succeeded from a local command timeout. Re-fetch
the remote object before retrying, because repeating a POST can create duplicate
replies or summaries.

## Do not

- Batch-triage all comments before discussing the first one.
- Start implementation before the final triage approval in `batch` mode, or
  before the item's decision is recorded in `apply-as-decided` mode.
- Treat bot authorship as a reason to ignore substantive feedback.
- Continue debating after the user has given a clear, recorded decision.
- Bundle unrelated feedback into one commit.
- Resolve a thread without verifying the reply and intended resolution.
- Set the ledger to `phase: "complete"` while any `PARK`, `OUT_OF_SCOPE`, or
  `NEEDS_CLARIFICATION` thread remains intentionally open (leave it at
  `phase: "summary"`). A `PARK` or `OUT_OF_SCOPE` thread that the user chose to
  resolve does not block `phase: "complete"` once its confirmed remote action
  (including resolution) is verified.
