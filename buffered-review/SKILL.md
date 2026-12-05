---
name: buffered-review
description: >-
  Use when the user asks to review changes one at a time, scrutinize already-applied changes with a fine-tooth
  comb, buffer proposed edits for approval, or flush an existing approval buffer.
---
# Buffered Review

Use this skill to inspect changes already made to files, review proposed edits, or do both with the user.
The buffer records proposals, the user's choices and the exact edits approved for writing to files.

The review follows this flow:

1. Identify the files and changes within scope and organize them into a queue of coherent review items.
2. Show and explain each item's diff, keeping changes already made separate from any proposed correction.
3. Discuss the item with the user, who can accept an existing change, approve a proposed edit, request revisions
   or defer the decision. Acceptance keeps an existing change; approval records an exact edit without writing it.
4. Record the user's choices in this chat. Once the item is resolved or deferred, present the next item
   automatically, keeping deferred items in the queue for later review.

When the user asks to flush, reread the current files, write the requested approved edits and check the result.
Report what was applied and what remains buffered. Flushing can happen at any point without ending the review
or discarding its progress.

The review is complete when every item within scope has been resolved. Approved edits may still await flushing.

# Review Setup

## On invocation

- Use this workflow only when the user explicitly requests it.
  - Ordinary editing and code-review requests do not start a buffered review.

## On review scope and continuity

- Identify the files or changes to review and the versions to compare from the conversation.
- When continuing a review, use its existing queue, recorded choices and buffered edits.
- Ask only about details that remain unclear.
- Establish whether the review covers existing changes, proposed edits or both.

## On existing changes

- Record the before and after versions so decisions refer to the exact change shown.
- Include modified, new, deleted and renamed files within the agreed scope.
- Present every change within that scope for the user's inspection, grouping related edits into coherent,
  understandable change sets.
- For a Git working-tree comparison with `HEAD`, include staged and unstaged changes and new files within the
  agreed scope.
  - If a file also contains unrelated changes, review only the relevant parts and identify what was skipped.
- Without Git, use saved versions or supplied diffs.

## On proposed edits

- Read the current files and identify the intended outcome.
- Record suggested changes in the buffer even when their exact wording or code still needs to be worked out.
  - For example, the user may ask to "make the error message clearer" before replacement text has been agreed.
  - Show the exact proposed changes before asking the user to approve them.

# Review Process

## On the queue

- Maintain a queue: the list of changes to present for review.
- Include every change within the agreed review scope.
- Group related changes and separate unrelated ones, even within one diff.
- Update the queue as proposals are added.
- Add corrections arising from a review of existing changes to the same buffer.
- Present one coherent item at a time; group small proposals when the user requests it.
- Show each proposal's identifier and the current total, such as `P3/8`.

## On each review item

1. **Explain the change.** State what changed or is proposed, why it matters and the supporting evidence.
   - Distinguish observed behavior from assumptions.
   - When reviewing changes already made to a file, show those changes separately from any further edits
     you propose.
2. **Show the diff with its location.** Put the filename, freshly checked line numbers and file version above
   the diff.
   - Keep line numbers out of the code. Show word-level changes when requested.
   - If earlier text is missing, an idea is not concrete or a text diff is unavailable, show what can be inspected
     and explain what cannot.
3. **Record the user's decision.** Follow the guidance under Decisions and Records.
   - Clarify ambiguous replies before recording approval.
   - If an earlier approval cannot be recovered, ask about that item rather than reconstructing the decision.
4. **Present the next item.** Continue after recording a decision, without waiting for "next".
   - Keep deferred items visible in the queue while reviewing other items, without repeatedly asking about them.

## On the current file

- Before proposing an edit, reread the file as it exists now; it may have been edited outside this session while
  the review was in progress.
  - Base the proposed edit on that content, preserving changes made since the version being reviewed.
- For requests that only reorganize text, preserve wording and procedural detail.
- Keep intentional alignment, agreed line widths and long-line exceptions.

# Decisions and Records

## On records

- Track proposals, the user's choices and review progress in this chat.
  - Save these records elsewhere, such as to a file on disk, only if the user requests it.
- For review items (`R1`, `R2`, etc.), record the file, exact change, version and status.
  - Use: awaiting review, accepted as shown, correction agreed, needs revision or deferred.
  - Link any proposed correction.
- For proposals (`P1`, `P2`, etc.), record the file, section or function, exact diff, proposal version,
  dependencies and status.
  - The exact diff contains the original and replacement.
  - Use: pending approval, approved, applied, already present or withdrawn.
- When reviewing a proposal itself, use its `P` identifier in the queue without a separate `R` record.
- Store each proposal's exact diff once in the buffer; leave unknown details unspecified.
- Record checks and results separately from decisions and file changes. Approval does not mean checks passed.

## On accepting existing changes

- When the user agrees to keep a change, record acceptance without changing the file.
- When the user objects, record the concern and propose a correction or reversal.
  - Leave the file unchanged until the user asks you to apply an edit.
- When the user approves a correction, mark the original review item "correction agreed".
  - If the correction is withdrawn or replaced by an unapproved proposal, mark the original item as needing a
    decision again.
  - If the user instead agrees to keep the existing change, record acceptance.

## On approving proposals

- For an idea without an exact diff, prepare the diff and obtain approval before including it in a flush.
- When the user approves a proposed diff, mark it approved in the buffer.
  - Write it to the file only when the user asks you to flush or apply it.

## On revised proposals

- If the user specifies an exact revision, mark that version approved.
- If the user asks to see a revision, present it for approval.
- The revised proposal replaces the earlier version; keep a record of which earlier versions were approved.
  - Each revised version needs approval through the user's exact revision instruction or approval of its
    displayed diff.

## On deferred and withdrawn edits

- Keep deferred review items outstanding until the user resolves them.
- Exclude withdrawn proposals from flushing.
- If an edit has already been applied, preserve its application history and propose a separate edit to reverse it.

# Applying and Completing the Review

## On flushing and resuming

- Apply buffered edits or revert existing changes only when the user asks you to do so.
- Before applying edits, when files change during review or when resuming, read this skill's
  [flushing-and-resuming.md](references/flushing-and-resuming.md).
  - It explains which approved edits to apply, how to handle changed files and how to preserve review progress.

## On completion

- Finish when every change within scope has been inspected and resolved by the user's decisions, including agreed
  corrections.
- Keep deferred items and unresolved revisions outstanding.
- Decisions can be complete while approved corrections await flushing.

## On reporting

- Report which review items are resolved and which remain outstanding.
- Report which approved edits have been applied and which remain buffered.
- Report which checks ran and whether they passed.
  - A failed check does not undo an edit already written.
- Keep confirmations brief.

# Git Actions

## On authorization

- Interpret "commit" from the conversation; it may mean applying the buffer rather than creating a Git commit.
  - Ask only if intent remains unclear.
- Obtain authorization for the Git operation itself.
  - Reviewing, approving or applying edits, or approving a commit message, does not authorize a Git commit, amend,
    push or publication.

## On scope and reporting

- Follow repository conventions and the authorized file scope.
- Report whether you applied edits to files or created a Git commit.
