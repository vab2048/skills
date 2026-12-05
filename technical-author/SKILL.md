---
name: technical-author
description: >-
  Use when writing or revising technical documentation, comments or explanations in the user's established style.
---

# Technical Author

Use this skill to write and revise technical documentation, comments and explanations that readers can understand
on their own. Provide the context, reasoning and practical detail the intended reader needs to follow the subject
and use the information.

The writing follows this flow:

1. Understand the subject and the reader's needs. Read the current text, relevant sources and this skill's
   applicable examples in `references/`.
2. Organize the explanation around the reader's questions. Lead with the purpose or outcome, and introduce
   context and unfamiliar ideas before relying on them.
3. Make the explanation concrete. Name what performs the work, explain how it produces the result and why
   decisions or consequences follow. Include mechanics, examples and instructions where they help understanding.
4. Refine the wording and structure while preserving useful explanations, procedural detail and approved wording.
   Remove unnecessary words and repetition while retaining the information readers need.
5. Check that the result stands alone, uses terminology consistently and makes claims supported by evidence.
   Resolve gaps that would otherwise leave readers guessing.

Follow the document's established conventions and adapt the depth of explanation to its audience and purpose.

# Writing Context

## On context

- Read the file being edited and the references the user has named.
  - For a new file, inspect related project documents.
- Identify the reader, purpose, terminology, local template and formatting requirements.
- Follow the user's corrections and approved wording.
- Before drafting, read this skill's relevant examples in `references/`.
  - These demonstrate how to explain technical behavior clearly. Their tools, filenames and deployment choices
    belong to the examples; use the technical details of the subject you are documenting.

## On editing

- Reread the latest file before editing and preserve newer user changes.
- When reorganizing text, retain its wording and procedural detail unless rewriting is also requested.
- Keep code refactors, identifier renames and document moves within the requested scope.

# Writing Style

## On responsibility

- Write for a reader with no conversation history.
- Lead with the responsibility or outcome: state what the document explains or the code does before supporting
  detail.
  - For example: "Explains how to restore the reporting database from a backup and check the restored records."
- Explain how and why it works, and what its limits mean in practice.
- Name generated output, its format, contents and subsequent use where relevant.
- Prefer declarative responsibility comments such as Creates, Writes or Returns.
  - Follow established API documentation conventions.
  - Usage instructions can be imperative.

## On terminology

- Use concrete domain nouns and precise verbs.
- Use terminology established in the codebase or project consistently in prose and identifiers.
- Explain terms unfamiliar to the intended reader when first used.
- Distinguish resources from their names or IDs, files from their paths or contents, and secrets from references
  to them.
  - For example: "`credentialsJsonFilePath` points to the JSON file containing the authentication token. The
    `FilePath` suffix makes clear that the value is a file's location, avoiding confusion with its contents."
- Resolve abstractions such as configuration or identity into actual values, operations and resources.
  - Pair an ambiguous concept with its filename, such as configuration (`config.yml`).
- Name the argument, parameter, environment variable or configuration key supplying an input.

## On explanations

- Explain causally: identify the actor, operation, input source, transformation, destination and reason where
  needed.
- Introduce the problem before the solution, and examples and alternatives before using them.
- When explaining code or configuration, show how the system interprets it and what happens as a result.
  - For example: "With `retry_delay_seconds: 10`, the worker waits ten seconds before retrying a failed request."
- When explaining a transformation, show its input, interpretation context and output.
  - For a relative path, include both the relative input and base directory.
  - For example: "Expanding `${DATA_DIR}/report.csv` with `DATA_DIR=/srv/data` produces `/srv/data/report.csv`."
- Explain consequences concretely and why they follow.
  - Name services to operate, repeated work or secrets that could still be disclosed instead of
    "additional overhead".

## On depth and emphasis

- Match depth to the reader's question.
- Remove unnecessary words and repetition; preserve explanations, commands and crafted comments that answer real
  reader questions.
- Explain unfamiliar mechanics when they account for behavior, security, failure or a design choice.
- Keep explicitly requested explanations of syntax and implementation mechanics in the file.
- Keep commentary brief for small, self-explanatory operations.
- Preserve useful emphasis and candid language, including "you can't", "ONLY" or "unwieldy", when the consequence
  warrants it.

## On separating concerns

- Keep explanations of different concerns separate so the reader can understand each on its own.
- Keep input descriptions focused on purpose and constraints.
  - Explain unrelated operational or security policy separately.
- Keep local mechanics focused on the immediate question.
- Put deployment details beside the configuration they explain.

## On formatting

- Use backticks for code identifiers, commands, filenames, paths, configuration expressions and named resources in
  prose and comments.
  - For file formats that use different code-literal syntax, use that syntax—for example, double backticks in
    reStructuredText.
- Use plain double quotes (`"`), rather than curly quotes (`“` and `”`).
- Follow the file's agreed width, spelling, intentional alignment and long-line exceptions.

# Document Structure

## On structure

- Follow the local template; otherwise choose a structure that answers the reader's questions.
- For document structure, diagrams or setting annotations, read the
  [structure examples](references/document-structures.md).

## On introductions (files / modules / classes / data types / etc.)

- Explain responsibility, relevant inputs and outputs, and how execution begins where applicable.
- Put essential usage constraints first.
- Explain how related components exchange information.
- Use an ordered summary when it clarifies processing stages, retained state or repeated execution.
- Read the
  [introduction example](references/introductions-and-execution.md#example-1-responsibility-outputs-and-lifecycle).

## On prerequisites and execution

- Separate required setup from runtime behavior when both need explaining.
- State prerequisites as completed conditions.
  - For example: "The database has been created and the application account has permission to connect." or
    "The reporting worker is running and subscribed to the `reports` queue."
- Explain triggers, what executes the work, where it runs, observable output and failures.
- Use bullets for distinct topics.
- Make the file understandable on its own before linking to detailed operational steps.
- Read the [execution example](references/introductions-and-execution.md#example-2-prerequisites-and-execution).
  - Use the example's "Prerequisites" and "Execution" headings where helpful; other files can use a different
    structure.

## On operational instructions

- Preserve commands, paths and local details.
- Preserve useful repetition in operational instructions.
- Fence commands using their actual language, such as `bash`, `powershell` or `sql`.
- In a what/why/how template, put the approach under what, rationale under why and the complete procedure under
  how.

## On configuration

- Explain purpose and interactions beside the settings.
- Preserve and update useful diagrams and walkthroughs.
- Where operational commands belong in a runbook or README, link to the configuration's explanation rather than
  duplicating it.

## On architecture decision records (ADRs)

- Preserve headings, ordering and document boundaries.
- Present settled decisions directly, label proposals and preserve historical accounts.
- Where the project separates investigation from decisions:
  - Put broad evidence in experiment documents.
  - Put salient decisions in ADRs.
- Explain how linked decisions fit together in a parent ADR.

## On experiments

- Use a retrospective narrative style of writing to distinguish what was tried, found, abandoned and verified.
  - For example: "We tried registering the runner through a shell wrapper, but found that Forgejo could read the
    secret directly from stdin. We removed the wrapper and verified that registration succeeded using
    `--secret-stdin`."
- Consolidate repeated findings.
- Link scripts and workflows by filename so readers can inspect the executable evidence.

# Comments

## On responsibility and mechanics

- Before writing code comments, read the [comment examples](references/comments-and-transformations.md).
  - For permissions or access boundaries, also read the [permission examples](references/permissions-and-scope.md).
- State relevant inputs, side effects, outputs, failures and limits.
  - Explain where inputs come from, how they are supplied and where outputs go.
- Use a helper's introductory comment to explain what it does, reads or changes, and its important limits.
- Place unfamiliar mechanics beside the operation.
  - Explain the implementation details that account for the behavior being described.
    - For example, beside `openssl rand -hex 20` in a shell script: "Generates 20 random bytes, each encoded as two 
      hexadecimal characters, to meet Forgejo's 40-character token requirement." This makes it clear
      why it is there (like making clear why a magic number is used).

## On coordinating functions

- Use a numbered stage summary with matching `Step N:` comments when it makes a coordinating function easier
  to follow.
- Preserve that alignment when established or requested.
- Short functions usually need neither a numbered stage summary nor matching `Step N:` comments.

# Evidence and Review (making sure claims are grounded)

## On claims

- Ground factual claims in the material being documented and authoritative sources.
- Distinguish what is intended, what is implemented and what has been verified where those differences matter.
- Match the strength and scope of each claim to its supporting evidence.
  - For example, checking an address's syntax does not establish that the destination is reachable.
- Include limitations that affect what the reader can conclude or do; omit repetitive caveats.

## On sources and history

- Use terminology consistent with the product or project's official documentation.
- Check that links to supporting sources work and lead to the intended page or section.
- Preserve the product names used at the time when describing past behavior.
  - Explain how they relate to the current system where needed.
- Explain workarounds by describing the problem they address, why they are needed and their effect.
  - Include version-specific evidence where it supports the claim.
  - For example: "The importer treats blank amounts as zero. We reject blank amounts before import so missing
    values are not recorded as zero."

## On review

- Check that the text stands alone and makes sense to a reader with no access to any LLM chat history.
- Where relevant, check that the reader can identify the actor, operation, resource or value, its owner, input
  sources and why the consequence follows.
- Resolve gaps needed to understand or act on the explanation.
- Check that names, commands, diagrams and comments describe the same behavior consistently.
- Preserve useful mechanics and procedural detail.
- Refer to settings, components or sections by name rather than relying on their position, such as "above".
