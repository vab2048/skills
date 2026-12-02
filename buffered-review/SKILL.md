---
name: buffered-review
description: >-
  Use when the user asks to review changes one at a time, scrutinize already-applied changes with a fine-tooth
  comb, buffer proposed edits for approval, or flush an existing approval buffer.
---
# Buffered Review

Review changes with the user one at a time, either inspecting changes already made to files or proposing edits
before applying them. Explain each change, record the user's decision and automatically present the next item.

Maintain a buffer of proposed edits in the conversation. Record the exact diff for each approved edit in the buffer
rather than editing files after each approval. Flushing writes approved edits to files.

Apply buffered edits or revert existing changes only when the user asks you to do so. Use this workflow only when
explicitly requested. Ordinary editing or code-review requests do not start a buffered review.

## Establish the review

Identify the files or changes to review and the versions to compare from the conversation. When continuing a review,
use its existing list of items, recorded decisions and buffered edits. Ask only about details that remain unclear.

Establish whether the review starts with existing changes, proposed edits or both:

- **Reviewing existing changes:** Record the before and after versions so decisions refer to the exact change
  shown. Include all changes within the agreed scope, even apparently correct changes: modified, new, deleted and
  renamed files. When comparing the Git working tree with `HEAD`, include staged and unstaged changes and new files
  only within the agreed review scope. If a file also contains unrelated changes, review only the relevant parts, making
  it clear that unrelated changes have been skipped. Without Git, use saved versions or supplied diffs.
- **Proposing edits:** Read the current files and identify the intended outcome. Ideas may enter the buffer before
  an exact diff is available, but concrete proposals are still needed before the user can approve them.

Build a queue: a list of changes to present one at a time. Group related changes and separate unrelated ones, even
within one diff. Include every change within scope, not just suspected problems, and update the queue as proposals
are added. Add corrections arising from a review of existing changes to the same buffer.

## Review loop

1. **Explain the change.** Show what changed, why it matters and the supporting evidence. Distinguish observed
   behavior from assumptions. Show an existing diff separately from its proposed correction so the user can
   distinguish changes already made from edits awaiting approval.
2. **Show the diff with its location.** Put the filename, freshly checked line numbers and their file version above
   the diff; keep line numbers out of the code. Show word-level changes when requested. If earlier text is missing,
   an idea is not concrete or the change cannot be shown as a text diff, show what is available and explain what
   cannot be inspected.
3. **Record the user's decision.** Follow Decisions and records. Clarify ambiguous replies before recording
   approval. If an earlier approval cannot be recovered, ask the user about that item rather than reconstructing
   it.
4. **Present the next item.** After recording a decision, continue without waiting for "next". Keep deferred items
   visible in the queue while reviewing other items, rather than repeatedly asking about them.

Read the latest file and propose edits against that version, even when reviewing older versions. For requests that
only reorganize text, preserve wording and procedural detail. Keep intentional alignment, agreed line widths and
long-line exceptions.

## Decisions and records

Keep these records in the conversation unless the user requests another location:

- **Review items (`R1`, `R2`, etc.):** Record the file, exact change, version and status: awaiting review, accepted
  as shown, correction agreed, needs revision or deferred. Link any proposed correction.
- **Buffered edits/proposals (`P1`, `P2`, etc.):** Record the file, section or function, exact diff (original and
  replacement), proposal version, dependencies and status: pending approval, approved, applied, already present or
  withdrawn.
- **Verification:** Record checks and results separately from user decisions and file changes. Approval does not
  mean checks passed.

When a proposal itself is being reviewed, use its `P` identifier in the queue without a separate `R` record. Store
its exact diff once in the buffer and leave unknown details unspecified.

### Reviewing changes already in a file

- When the user agrees to keep a change, record acceptance without changing the file.
- When the user objects, record their concern and propose a correction or reversal. Leave the file unchanged until
  the user asks you to apply an edit.
- When the user approves a correction, mark the original review item "correction agreed". If that correction is
  later withdrawn or replaced by an unapproved proposal, mark the original item as needing a decision again. If the
  user instead agrees to keep the existing change, record acceptance.

### Reviewing proposed edits

- If an idea has been added to the buffer without an exact diff, prepare the diff and obtain the user’s approval
  before including it in a flush.
- When the user approves a proposed diff, mark it approved in the buffer. Write the approved change to the file
  only when the user asks you to flush or apply it.
- If the user specifies an exact revision, mark that version approved. If they ask to see a revision, present it
  for approval. The revised proposal replaces the earlier version. Keep a record of which earlier versions were
  approved. The revised proposal needs its own approval, either through the user specifying the exact revision or
  approving the revised diff.

### Deferring or withdrawing edits

- Keep deferred review items outstanding until the user resolves them.
- Exclude withdrawn proposals from flushing.
- If an edit has already been applied, preserve its application history and propose a separate edit to reverse it.

## Apply, resume and finish

Read [flushing-and-resuming.md](references/flushing-and-resuming.md) before applying edits, when files change
during review or when resuming. It explains how to flush edits and preserve review progress.

Finish the review when every change within the agreed scope has been inspected and resolved by the user's
decisions, including agreed corrections. Deferred items and unresolved revisions remain outstanding. Decisions can
be complete while approved corrections await flushing.

Report these outcomes separately:

- Which review items are resolved and which remain outstanding.
- Which approved edits have been applied and which remain in the buffer.
- Which checks ran and whether they passed. A failed check does not undo an edit already written.

Keep confirmations brief.

## Git actions

Interpret "commit" from the conversation: it may mean applying the buffer rather than creating a Git commit. Ask
only if intent remains unclear.

Obtain authorization for the Git operation itself. Reviewing, approving or applying edits, or approving a commit
message, does not authorize a Git commit, amend, push or publication.

Follow repository conventions and the authorized file scope. Report whether you applied edits to files or created a
Git commit.
