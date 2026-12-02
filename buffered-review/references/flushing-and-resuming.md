# Flushing edits and resuming review

## Flushing the requested edits

When the user asks to flush or apply edits, write approved edits from the buffer to files as follows:

1. **Select the requested edits.** `flush P2` applies only proposal `P2`, if approved; `flush` applies all approved
   edits not yet applied. Leave unapproved and withdrawn proposals untouched. Accepted existing changes need no
   rewriting.
2. **Check dependencies.** Hold edits requiring an unapproved edit or one outside the requested scope. Keep them
   buffered and explain the dependency. Apply independent approved edits without expanding the scope.
3. **Check the current file.** Reread each file immediately before editing. Locate the change using the proposal's
   recorded context; shifted line numbers alone do not invalidate approval. If the location is unclear, hold the
   edit and ask the user. Preserve unrelated changes, comments and diagrams, and handle these cases before writing:
   - **The approved change is already present:** Record "already present" without duplicating it or claiming you
     applied it. Its presence does not establish that the user reviewed or accepted it.
   - **Newer edits overlap the proposal:** Preserve them. Follow later explicit user directions resolving the
     overlap; otherwise obtain approval for a revised diff or scope. Retain earlier approvals as history.
4. **Write the edits.** Apply edits in the order their dependencies require. Mark them applied only after writing.
   Report exactly what was written and what remains, including partial application. Keep unapplied edits buffered
   and explain why they were held.
5. **Check and report the result.** Inspect the diff and run appropriate checks. Record results separately from
   written edits. Report failures; they do not authorize further unapproved edits.

## Preserve coverage and resume accurately

Keep the original comparison, queue, decisions, buffered edits and stopping point across turns and flushes.

When resuming or reconciling the review with changed files:

1. **Retain the original comparison.** Keep its before and after versions fixed as review evidence. Record
   corrections to current files separately.
2. **Update the queue.** Reopen items if their reviewed changes have since been altered. Retain unaffected
   decisions and version history. Add new changes within scope for review without assuming acceptance.
3. **Link applied corrections to their review items.** Record which proposal corrected which original change so
   corrections are not reviewed as unrelated new changes. Applying the exact approved diff needs no further
   approval. Reopen review if the result differs or new evidence calls the earlier decision into question.
