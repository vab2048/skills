# Editing and review workflow

Keep the writing principles separate from the mechanics of reviewing changes. Follow the current task's
instructions and authorization. Use buffered review only when that mode has been established.

## Read the current file before each edit

The user edits files, rebases and creates fixups outside the session. Refresh the exact file immediately
before editing. If a proposal is based on older text, reconcile it with the current version and preserve
unrelated edits. A reminder that the user changed a file is a direct instruction to refresh it.

Preserve crafted comments, diagrams and reference material in the correct place. During a product
migration, keep terminology-only changes separate from behavior changes when requested. For an authorized
behavior change, update diagrams to describe it rather than deleting them. Preserve historical product
names; when historical clarification is in scope, add a useful note or ADR link.

## Make proposals easy to inspect

Show one small, coherent proposal at a time when reviewing incrementally. Put freshly verified line
numbers above each diff; keep fake line numbers out of code. Use word-level changes when the user wants
to inspect a small wording change within a long line.

Preserve wording when the request is structural: splitting a Why into parallel bullets or moving steps
under How does not call for rewriting those steps. Keep intentionally aligned bullets and deliberate
long-line exceptions. Apply the target's agreed width rather than wrapping mechanically.

## Maintain an approval buffer when requested

Track each proposal's target, exact approved wording and status. Keep settled requirements, proposed
wording, buffered approvals, applied changes and verification results distinguishable.

| Event in an established buffered review | Action |
| --- | --- |
| User approves or says to buffer a proposal | Record it without changing the file; show the next pending proposal automatically. |
| User revises a proposal | Replace that proposal's wording and resolve its approval status from the reply. |
| User says “flush” | Refresh the affected files and apply only approved buffered changes. |
| Current text conflicts with approved wording | Preserve the user's newer edits; resolve the changed proposal before applying it. |
| User says “commit” | Treat this as separate authorization for the specified commit. |

“Yes, do that” can mean buffer the proposal when that is the established review mode. Outside that mode,
use the current task's ordinary edit authorization. Keep the buffer and stopping point intact across
turns; the user should not have to request the next proposal repeatedly.

## Apply and report precisely

Make minimal, coherent changes. Verify that the diff contains the approved changes and preserves other
text. Keep code behavior changes within the task's scope and run checks appropriate to those changes.

Creating or applying text does not authorize committing, amending, pushing or publishing. A baseline
commit made to inspect later diffs is not permission to amend it. When a commit is requested, follow the
repository convention; this user has favored conventional subjects and “as part of” a migration over
“in preparation for.” Describe the substantive change.

Keep confirmations short. State what was applied and its verification status; “Applied; not committed”
is enough when that answers the question. Avoid a generic end summary that repeats the entire diff.
