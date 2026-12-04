---
description: >-
  Read when choosing or adapting the structure of technical documentation. Covers organization, navigation
  and embedded illustrations.
---

# Document structures

Use these patterns when they fit the reader's questions and the local template.

## On questions

- Put top-level `Q:` and `A:` at the same indentation.
- Put supporting questions in sub-bullets, with answers beneath them and no repeated Q/A labels.

## On experiments

- Under each goal, link its conclusion or achieved outcome to the corresponding case-study heading.
- Link workflow filenames individually as nested bullets beneath experiment entries.

## On decisions

- When following a Decisions/Discussions structure:
  - Use an ordered index with one line per entry.
  - Place the detailed `Discussion:` or `Decision:` sections nearby.

## On procedures

- When reorganizing instructions into what/why/how sections, keep the complete procedure and useful warnings
  under how.
- Use plain section labels.
- Format commands as code blocks using the document format's syntax, identifying the command language where supported.
  - For example, in Markdown, open the block with three backticks followed by `bash` or `java`, and close it
    with three backticks.
  - Start with the command itself, without a blank line at the beginning of the block.

## On diagrams

- Format ASCII diagrams and text-based trees as preformatted blocks so spacing is preserved.
- When embedding diagrams or code examples in comments, use the source language's comment syntax and preserve
  indentation.
- When a Markdown code block contains triple backticks, use a longer enclosing fence so the inner backticks
  do not close the outer block.

## On configuration keys

- Preserve the names and explain settings beside them at matching indentation.
