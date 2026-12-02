---
name: technical-author
description: >-
  Use when writing or revising technical documentation or code and configuration comments in the user's
  established style, including ADRs, experiment reports, READMEs, runbooks, and script documentation;
  especially when explanations feel cryptic, fluffy, disconnected, or unclear to someone arriving cold.
---

# Technical Author

Write technical documents and comments for a reader with no conversation history. Explain what the system or code
does, how and why it works, and what its limits mean in practice. Remove repetition while preserving explanations,
commands and crafted comments that answer real reader questions.

## Establish the context

Read the file being edited and the references the user has named. For a new file, inspect related project documents.
Identify the reader, purpose, terminology, template and formatting requirements. Follow the user's corrections and
approved wording.

Reread the latest file before editing and preserve newer user changes. When reorganizing text, retain its wording
and procedural detail unless rewriting is also requested. Keep code refactors, identifier renames and document
moves within the requested scope.

Before drafting, read the references linked for the relevant task below. Transfer their explanatory reasoning;
product names, commands, filenames and deployment choices are illustrations rather than requirements.

## Write the explanation

1. **Lead with the responsibility or outcome.** State what the document explains or the code does before supporting
   detail. Use concrete domain nouns and precise verbs. Name generated output, its format, contents and subsequent
   use where relevant. Prefer declarative responsibility comments such as Creates, Writes or Returns, following
   established API documentation conventions.
   Usage instructions can be imperative.

2. **Make the nouns precise.** Distinguish a resource from its name or ID, a file from its path or contents, and a
   secret from a reference to it. Use terminology established in the codebase or project consistently in prose and
   identifiers. Resolve abstractions such as configuration or identity into actual values, operations and resources.
   Pair an ambiguous concept with its filename, such as configuration (`config.yml`). Name the argument, parameter,
   environment variable or
   configuration key supplying an input.

3. **Explain causally.** Identify the actor, operation, input source, transformation, destination and reason where
   needed. Introduce the problem before the solution and an example before drawing conclusions from it. Connect
   syntax to behavior. A transformation example needs its input, interpretation context and output: resolving a
   relative path needs both the relative input and base directory.

4. **Match depth to the reader's question.** Explain unfamiliar mechanics when they account for behavior, security,
   failure or a design choice. Keep explicitly requested explanations of syntax and implementation mechanics in the
   file. Small, self-explanatory operations need little commentary.

5. **Keep concerns separate.** Keep input descriptions focused on purpose and constraints. Explain unrelated
   operational or security policy separately. Keep local mechanics focused on the immediate question and deployment
   details beside the configuration they explain.

6. **Explain consequences concretely.** Name services to operate, repeated work or secrets that could still be
   disclosed instead of saying "additional overhead". Preserve useful emphasis and candid language, including
   "you can't", "ONLY" or "unwieldy", when the consequence warrants it.

Use backticks for code identifiers, commands, filenames, paths, configuration expressions and named resources in
prose and comments. Follow the format's equivalent code-literal syntax where needed, such as double backticks in
reStructuredText. Use plain double quotes. Follow the file's agreed width, spelling and intentional alignment or
long-line exceptions.

## Fit the document or file

Follow the local template; otherwise choose a structure that answers the reader's questions.
For document structure, diagrams or setting annotations, read the
[structure examples](references/document-structures.md). Preserve useful repetition in operational instructions.

- **Architecture decision records (ADRs):** Preserve headings, ordering and document boundaries. Present settled
  decisions directly, label proposals and preserve historical accounts. Where the project separates investigation
  from decisions, put broad evidence in experiment documents and salient decisions in ADRs. A parent ADR should
  explain how linked decisions fit together.

- **Experiments:** Distinguish what was tried, found, abandoned and verified using retrospective narrative.
  Consolidate repeated findings. Link scripts and workflows by filename so readers can inspect the executable
  evidence.

- **Operational steps:** Preserve commands, paths and local details. Fence commands using their actual language,
  such as `bash`, `powershell` or `sql`. In a what/why/how template, put the approach under what, rationale under
  why and the complete procedure under how.

- **File and module introductions:** Explain responsibility, relevant inputs and outputs, and how execution begins
  where applicable. Put essential usage constraints first. Explain how related components exchange information.
  An ordered summary can clarify processing stages, retained state and repeated execution. Read the
  [introduction example](references/introductions-and-execution.md#responsibility-outputs-and-lifecycle) before
  drafting.

- **Configuration:** Explain purpose and interactions beside the settings. Preserve and update useful diagrams and
  walkthroughs. Where the project separates operational commands into a runbook or README, link to the
  configuration's explanation rather than duplicating it.

- **Prerequisites and execution:** Separate required setup from runtime behavior when both need explaining.
  State prerequisites as completed conditions. Explain triggers, what executes the work, where it runs, observable
  output and failures. Use bullets for distinct topics and link operational steps after making the file
  understandable on its own. Read the
  [execution example](references/introductions-and-execution.md#prerequisites-and-execution) before drafting;
  its headings are not mandatory elsewhere.

- **Code comments:** State relevant inputs, side effects, outputs, failures and limits. Explain where inputs come
  from, how they are supplied, and where outputs go. A helper's header explains what it does, reads or changes,
  and its important limits. Place unfamiliar mechanics beside the operation, explaining input channels,
  transformations, destinations and secret handling. Before writing code comments, read the
  [comment examples](references/comments-and-transformations.md). For coordinating functions whose stages need
  explanation, use an ordered summary with matching `Step N:` comments. Preserve that alignment when established or
  requested; short functions usually need no numbering. When implementation changes are in scope, purpose-named
  helpers can separate orchestration from construction, validation, transformation or persistence.
  For comments describing permissions or access boundaries, read the
  [permission examples](references/permissions-and-scope.md).

## Ground the claims

Check explanations against the code and available evidence. Distinguish source inspection, mocked checks, real
execution and deployment assumptions. Include limitations that change the reader's conclusion without repeating
routine caveats.

Keep each claim's unit and scope exact: valid address syntax does not establish reachability. Distinguish intended
design, implementation and verified outcomes. Explain compatibility handling the code actually performs;
hypothetical concerns do not justify adding behavior.

Use upstream terminology and verify authoritative links and anchors. Preserve historical product names when
describing past behavior. Explain a workaround's mismatch, necessity and effect, with version-specific evidence
where it supports the claim.

## Review before delivery

Read the result without the conversation. Can the reader identify who does what, which operation is performed,
which resource or value is involved, whose resource it is, where inputs come from and why the consequence follows?
Resolve gaps needed to understand or act on the explanation. Introduce examples and alternatives before using them.

Check names, commands, diagrams and comments together. Preserve useful mechanics and procedural detail; name
settings instead of relying on fragile references such as "above".
