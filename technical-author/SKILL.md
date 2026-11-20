---
name: technical-author
description: >-
  Use when writing or revising technical documentation or code and configuration comments in the user's
  established style, including ADRs, experiment reports, READMEs, runbooks, and script documentation;
  especially when explanations feel cryptic, fluffy, disconnected, or unclear to someone arriving cold.
---

# Technical Author

Write for a reader who has no conversation history. The reader should understand the purpose, mechanics,
reasons, boundaries and consequences from the artifact itself. Concision means removing unnecessary words
and repetition while retaining the detail that answers a real reader question. Carefully crafted comments
are part of the deliverable.

## Establish the context

Before drafting, read the file being edited and any files or examples the user asks you to follow. For a
new file, inspect related project documents to identify the established structure and formatting.
Identify who will read the file, what it should explain, which technical terms it uses, and any formatting
requirements. Follow the user's corrections and approved wording. Before editing, read the latest version
of the file and preserve changes the user has made since the previous draft.

When editing an existing artifact or reviewing proposals, read
[review-workflow.md](references/review-workflow.md). When drafting substantial explanations or calibrating
comment depth, read [examples.md](references/examples.md), which contains accepted wording and its rationale.
These examples illustrate writing decisions; they are not current product documentation.

## Write the explanation

1. **Lead with the actual responsibility or outcome.** Open a script, file or function with one or two
   concrete lines, then give usage and detail. For generated output, name the tangible artifact, format,
   contents and subsequent use where relevant. Use declarative third-person verbs such as Creates,
   Writes, Registers, Receives and Returns. Usage instructions can be imperative.
2. **Make the nouns precise.** Distinguish a resource from its name, ID, file path, contents and secret.
   Use the same domain terms in identifiers and prose. Resolve abstractions such as configuration,
   identity or control into the actual values, operations and resources involved.
3. **Explain causally.** Identify the actor and operation, then the relevant inputs, transformation,
   destination and reason. Introduce the problem before the solution, and an example before drawing
   conclusions from it. Connect syntax to the value or behavior it produces.
4. **Match depth to the reader's question.** Explain unfamiliar mechanics when they account for a
   transformation, security property, failure or design choice. Explicitly requested explanations of
   symbols and shell behavior belong in the file. Small, self-explanatory operations need little text.
5. **Keep concerns separate.** An argument description explains that argument's role and constraints.
   Put storage policy or security guidance nearby under its own explanation. Keep useful emphasis and
   candid language, including “you can't,” “ONLY” or “unwieldy,” when justified by the consequence.
6. **Close the reasoning.** State the concrete consequence and why it follows. Name added services,
   repeated work or retained credential exposure rather than summarizing everything as overhead.

## Fit the artifact

- **ADRs:** Follow the actual reference ADR's headings and ordering. Present a settled decision directly.
  Keep broad investigation in an experiment document and salient decisions in ADRs. A parent ADR should
  explain how linked decisions fit together and include useful historical context.
- **Experiments:** Distinguish what was tried, found, abandoned and verified using retrospective narrative.
  Consolidate repeated findings. Link executable evidence using workflow filenames when available.
- **Operational steps:** Preserve actionable commands, paths and local details. Use fenced `bash` blocks.
  When the local template uses what/why/how, put the approach under what, the rationale under why and
  the full procedure under how. Keep the user's existing How bullets intact during a structural edit.
- **Configuration:** Keep the explanation where readers need it. A Compose file can carry its own purpose,
  flow diagram and numbered walkthrough of services, secrets, volumes and dependencies. A README can
  link to that explanation and provide operational commands. Update existing diagrams accurately.
- **Code comments:** State inputs, side effects, outputs and failures where needed. Distinguish positional
  arguments, stdin, stdout and file output. For a coordinator with three or more distinct operations,
  describe the ordered steps in its function comment and match inline `Step N:` comments to them.
  Keep detailed construction, validation, transformation and persistence in purpose-named helpers when
  implementation work is in scope. A writing request alone does not authorize a code refactor.

Optional structures serve the current artifact: what/why/how, Discussion:/Decision:, a question-led
executive summary, or goals with linked findings. They are not universal templates. Preserve useful
intentional repetition in operational instructions. Use plain labels rather than decorative bold when
following the user's what/why/how format.

## Ground the claims

Check explanations against the actual code and available evidence. Distinguish source inspection, mocked
checks, real execution and deployment assumptions. Include a validation limitation when it changes what
the reader can conclude; routine caveats do not need repeating throughout the narrative.

Keep the unit and scope of each claim exact: one registration per scope does not imply one scope per
daemon. Basic URL formatting checks do not establish connectivity. A permissions command alone does not
prove identical protection on every filesystem. Describe observed behavior; speculative compatibility
handling needs its own evidence and authorization.

Use upstream terminology for product-specific concepts. Verify precise source links and anchors when
relying on them. Explain a workaround's mismatch, necessity and effect; keep version-specific evidence
where it supports the claim. Preserve historical product names in historical accounts.

## Review before delivery

Read the result from top to bottom without the conversation. Resolve “which object?”, “whose resource?”,
“what operation?”, “where does this value come from?” and “why does this follow?” wherever the answer is
needed. Check that an example or alternative has an introduction and that useful mechanics survived
editing. Name the relevant setting instead of relying on fragile positional references such as “above.”

Check names, commands, diagrams and comments together for consistency. Apply the artifact's actual line
width and spelling conventions; the prior Bash script's 120-column limit and an ADR's approximately
110-column wrapping are local choices. Keep chat confirmations short and distinguish proposed wording,
buffered approvals, applied files and verified outcomes.
