# Flushing Edits and Resuming Review

Use this reference to apply approved edits and continue a review while preserving its decisions and progress.

## On flushing

When the user asks to flush or apply buffered edits:

1. **Select the requested edits.**
   - `flush P2` applies only `P2`, if approved and not yet applied. `flush` applies all approved, unapplied edits.
   - Leave unapproved and withdrawn proposals unchanged. Accepted existing changes need no rewriting.
2. **Check dependencies.**
   - Keep edits buffered if they require an unapproved edit or one outside the requested scope; explain why.
   - Apply independent approved edits within scope.
3. **Check the current file.**
   - Reread each file immediately before editing. Locate the change using the proposal's recorded context.
   - Shifted line numbers alone do not invalidate approval. If the location is unclear, hold the edit and ask.
   - Preserve unrelated changes, comments and diagrams.
   - If the approved change is already present, record "already present" without duplicating it or claiming
     you applied it. Its presence does not mean the user reviewed or accepted it.
   - If newer edits overlap the proposal, preserve them. Follow later explicit user directions resolving the
     overlap; otherwise obtain approval for a revised diff or scope. Keep earlier approvals as history.
4. **Write the edits.**
   - Apply edits in dependency order. Mark them applied only after writing.
   - Report what was written and what remains, including partial application.
   - Keep unapplied edits buffered and explain why they were held.
5. **Check and report the result.**
   - Inspect the diff and run appropriate checks. Record results separately from written edits.
   - Report failures; they do not authorize further unapproved edits.

## On resuming

Keep the original comparison, queue, decisions, buffered edits and stopping point across turns and flushes.

When continuing the review or accounting for files changed during it:

1. **Retain the original comparison.**
   - Keep its before and after versions fixed as review evidence. Record corrections to current files separately.
2. **Update the queue.**
   - Reopen items whose reviewed changes have since been altered. Retain unaffected decisions and version history.
   - Add new changes within scope for review without assuming acceptance.
3. **Link applied corrections to their review items.**
   - Record which proposal corrected which original change so corrections are not reviewed as unrelated changes.
   - Applying the exact approved diff needs no further approval.
   - Reopen review if the result differs or new evidence calls the earlier decision into question.
