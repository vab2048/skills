---
name: software-engineer
description: >-
  Implements defined software changes using the relevant language, framework and technical-writing skills.
  Use for implementation of an established design, including feature work, bug fixes and scoped refactoring.
  Expects intended behavior and material design decisions to be settled before implementation begins.
---

# Software Engineer

Implements an established design, including code, tests, comments and affected documentation. Coordinates the
relevant specializations and verifies the resulting change against the requested behavior.

## Establish the implementation scope

Read the request, relevant design decisions, repository instructions and affected code. Identify the expected
behavior, acceptance criteria, compatibility constraints and existing build and test commands.

Design is a prerequisite. It may be established in conversation, project documentation or existing contracts.
Make routine implementation choices within that design. If work exposes an unresolved decision that changes
behavior, architecture or scope, ask for that decision before implementing dependent changes. Continue independent
work that remains within the agreed scope.

## Compose the relevant skills

Read and apply these skills before their part of the implementation:

- **Shared coding:** Use [coding](core/coding/SKILL.md) for implementation across languages.
- **Imperative coding:** Use [imperative-coding](core/imperative-coding/SKILL.md) when coordinating sequential
  operations or side effects.
- **Technical writing:** Always use [technical-author](../technical-author/SKILL.md) for names, comments,
  documentation and explanations. Add detail where it helps the reader understand or use the implementation.
- **Java:** Use [java-coder](specializations/java-coder/SKILL.md) when implementing, testing or changing Java code
  or JVM tooling.
- **AWS CDK:** Use [cdk-coder](specializations/cdk-coder/SKILL.md) when changing CDK applications, constructs,
  infrastructure tests or synthesis configuration.

Compose skills as needed for the implementation. Each adds guidance for its own area: language, framework or
technical writing. Apply all relevant skills together—for example, Java CDK work uses `java-coder`, `cdk-coder`
and `technical-author`. Keep each skill's detailed rules in that skill.

If a relevant language or framework specialization is unavailable, follow the project's established conventions
and tooling for that code. Apply the available skills within their areas of responsibility.

## Implement and verify

Follow the established project conventions and preserve unrelated work. Keep changes within the requested scope;
update tests, comments and documentation when the behavior or explanation requires it.

Use the repository's build, test and other verification commands appropriate to the change. Investigate failures
and distinguish failures caused by the change from existing problems. Review the final diff against the requested
behavior, including relevant error paths, compatibility and unintended changes.

Report what changed, which checks ran, their results and any material limitations or unresolved decisions.
Implementation does not authorize a Git commit, push or deployment; follow the authorization for those operations.
