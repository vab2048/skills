---
name: imperative-coding
description: >-
  Use when implementing or refactoring imperative code that coordinates sequential operations or side effects.
---

# Imperative Coding

## On procedural orchestration

- For a function, method or constructor that coordinates three or more distinct operations, structure its body as a
  readable sequence of named steps.
- Keep the coordinating function or method at the orchestration level.
  - Extract detailed construction, transformation, validation, or persistence logic into purpose-named helpers
    when this makes the sequence easier to understand.
  - Name extracted helpers after the outcome they produce, such as `createDomainIdentity()` or
    `publishConnectionOutputs()`.
- Add a documentation comment to the coordinating function, method or constructor that:
  - States the overall outcome.
  - Lists the steps in execution order.
  - Identifies important side effects, resources created, and lifecycle boundaries.
- Add an inline `Step N:` comment immediately before each corresponding section.
  - Explain the purpose or reason for the step, not merely what the syntax does.
  - Keep its terminology and ordering consistent with the documentation comment.
- Make important hidden side effects explicit near the call that causes them.
  - For example, if a builder call implicitly creates several infrastructure resources, document their number and
    types.
- Preserve existing comments and update them when refactoring changes a step's responsibility or ordering.
- Do not use numbered steps for simple functions or methods, ordinary getters, small calculations, or
  self-explanatory control flow.

The following Java constructor illustrates these principles; they apply across imperative languages.

```java
/// Provisions the capability in four steps:
///
/// 1. Validate and resolve its external dependencies.
/// 2. Create the primary resource and its automatically managed supporting resources.
/// 3. Create supporting resources that require an explicit policy.
/// 4. Publish non-secret outputs for consumers.
CapabilityStack(...) {
    // Step 1: Resolve externally owned dependencies before defining managed resources.
    DependencyReferences references = resolveDependencies(properties);

    // Step 2: Create the primary resource and its automatically generated supporting resources.
    PrimaryResource resource = createPrimaryResource(references, properties);

    // Step 3: Add the explicit policy that the primary construct cannot infer.
    createPolicyResource(references, properties);

    // Step 4: Publish the stable, non-secret values consumers need.
    publishOutputs(resource, properties);
}
```


