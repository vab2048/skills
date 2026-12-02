---
description: >-
  Read when choosing or adapting the structure of technical documentation. Covers organization, navigation
  and embedded illustrations.
---

# Document structures

Choose a structure that answers the reader's questions and fits the local template. The patterns below are
options for particular documents, rather than a format to impose everywhere.

- **Questions:** Put top-level `Q:` and `A:` at the same indentation. Supporting questions can have sub-bullets
  with answers beneath them, without repeated Q/A labels.
- **Experiments:** Link achieved/conclusion sub-bullets under goals to case-study headings. Link workflow filenames
  individually as nested bullets beneath experiment entries.
- **Decisions:** Use an ordered one-line index and nearby `Discussion:` or `Decision:` sections when following a
  Decisions/Discussions arrangement.
- **Procedures:** Preserve the complete procedure and useful warnings under how in a what/why/how conversion. Use
  plain labels and language-tagged command fences, with no blank line after the opening fence.
- **Diagrams:** Fence ASCII diagrams and key trees. Keep embedded diagrams and fences inside the source language's
  comment syntax, preserving indentation. Use longer enclosing fences when the contents contain triple backticks.
- **Configuration keys:** Distinguish names that identify entries from settings that control behavior. Preserve
  names and explain settings beside them at matching indentation.
- **Phases:** When following `Phase 1/4 (4 Steps): ...`, restart ordered numbering per phase.
