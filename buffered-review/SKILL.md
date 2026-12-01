---
name: buffered-review
description: >-
  Use when the user asks to buffer proposed edits or review and approve changes before applying them,
  including requests to flush an existing approval buffer.
---

# Buffered Review

Record approved edits without changing files until the user asks you to apply them. This is buffered
review: approval adds an edit to the buffer; a request to apply or “flush” it changes the files.
Use this workflow only when agreed for the task. An ordinary request to edit a file does not start a buffer.

## Read the current file before each edit

Files may change outside the session. Refresh the exact file immediately before editing. If a proposal
is based on older text, reconcile it with the current version and preserve unrelated edits. Follow the
user's latest explicit direction when it replaces earlier approved wording; approval is not a reason to
restore wording they have since revised.

Preserve crafted comments, diagrams and reference material in the correct place. During a product
migration, keep terminology-only changes separate from behavior changes when requested. For an authorized
behavior change, update diagrams to describe it rather than deleting them. Preserve historical product
names; when historical clarification is in scope, add a useful note or ADR link.

## Make proposals easy to inspect

Show one small, coherent proposal at a time when reviewing incrementally. Put freshly verified line
numbers above each diff; keep fake line numbers out of code. Use word-level changes when the user wants
to inspect a small wording change within a long line.

When the user asks only to reorganize text, change its placement or formatting while preserving its
wording and detail. Rewrite it only if the user also requests wording changes. Keep intentionally aligned
bullets and deliberate long-line exceptions. Apply the target's agreed width rather than wrapping mechanically.

## Maintain an approval buffer when requested

For each proposal, record the file and text to change, the proposed or approved replacement, and whether
it is awaiting approval, approved for later application or already applied. Record verification results
separately; approval does not mean a file has changed or that a check has passed.

| Event in an established buffered review      | Action                                                                                                                                                     |
|----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| User approves or says to buffer a proposal   | Record it without changing the file; show the next pending proposal automatically.                                                                         |
| User revises a proposal                      | Update the proposal with the user's revision. Mark it approved if the reply approves that wording; otherwise keep it pending.                              |
| User says “flush”                            | Refresh the affected files and apply only approved buffered changes.                                                                                       |
| Current text conflicts with approved wording | Preserve the user's newer edits; resolve the changed proposal before applying it.                                                                          |
| User says “commit”                           | Interpret the word in context; it does not necessarily authorize a Git commit. Create a Git commit only when the user's instruction clearly refers to Git. |

“Yes, do that” can mean buffer the proposal when that is the established review mode. Outside that mode,
use the current task's ordinary edit authorization. Keep the buffer and stopping point intact across
turns; the user should not have to request the next proposal repeatedly.

## Apply and report precisely

Make coherent changes within the requested scope: a sentence correction needs a small diff, while an
authorized generalization pass can revise several related sections. Verify that the diff contains the
intended changes and preserves unrelated text. Keep code behavior changes within the task's scope and
run checks appropriate to those changes.

Creating or applying text does not authorize committing, amending, pushing or publishing. A baseline
commit made to inspect later diffs is not permission to amend it. When a Git commit is requested, follow the
repository convention; this user has favored conventional subjects and “as part of” a migration over
“in preparation for.” Describe the substantive change.

Keep confirmations short. State what was applied and its verification status; “Applied; not committed”
is enough when that answers the question. Avoid a generic end summary that repeats the entire diff.
