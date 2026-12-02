---
name: coding
description: >-
  Use when implementing or refactoring code in any language, alongside the relevant language and framework skills.
---

# Coding

Applies shared coding principles alongside language and framework guidance.

## On mutability

- Prefer immutability over mutability.
  - Mutability for loop variables and other obvious use cases is perfectly acceptable.
  - Mutability which improves readability is acceptable. If this is done, put a comment explaining why.

## On naming

These rules apply across languages. The examples use Java for illustration; choose names from the application's
own domain.

- Name values, fields and functions after the concepts they represent. Include the role or
  relationship that distinguishes them from other concepts used together. For example, `billingAddress` and
  `deliveryAddress` identify different roles of an address;
  `buildProjectUser` identifies the user associated with a build project.
- Distinguish an object from its identifier, name, contents, or a resource that stores those values. For example,
  `customer` and `customerId` represent different things. Similarly, `buildProject` is a project resource,
  `buildProjectName` is its name, and `buildProjectSsmParameter` is the SSM parameter that stores that name.
- Use established domain terminology. For example, `logGroup` identifies a CloudWatch log group, while `logs` suggests
  log entries or output. Include service or resource terms when they identify what the object represents, rather than
  mechanically appending its type.
- Keep names concise where the enclosing context already identifies the role. For example,
  `BuildProjectResources.project()` and `.logGroup()` are clear within that type. Where build and deploy resources are
  used together, distinguish them with names such as `buildProject` and `deployProject`.
- Introduce a meaningfully named local when repeated nested access obscures the value being used. Preserve behaviour:
  a local is appropriate when the value can be read once and reused; retain separate evaluations when their timing or
  side effects matter.
- Name functions and methods after their operation or outcome. When callers need to distinguish domain roles,
  include that distinction in the method names. For example, `createTriggerUserForBuildProject` and
  `createTriggerUserForDeployProject` distinguish the project each user will access.
- Use consistent domain terms in identifiers and comments.

Example: naming a repeatedly accessed value in an order-processing application, where the customer's email address
remains unchanged during these calls.

Before:

```java
sendReceipt(order.customer().emailAddress());
recordReceiptRecipient(order.customer().emailAddress());
```

After:

```java
var customerEmailAddress = order.customer().emailAddress();
sendReceipt(customerEmailAddress);
recordReceiptRecipient(customerEmailAddress);
```

## On logging

- Mask any PII, secrets, passwords in log output.
- Log judiciously at DEBUG and TRACE and only at INFO when it makes sense to always output something.

## On testing

- When generating dummy variables, put "dummy" (adjust for case as needed) in the variable name if it helps.
  This includes env vars.

## On refactoring

- When you change existing code which contains comments, be sure to keep the comments and not lose them.
  - Also make sure (if needed) to edit the comment so it is still accurate.
- When renaming a file tracked by Git, preserve its history and check that Git detects the change as a rename.

## On configuration

- Keep actual secret values out of source code and checked-in configuration. Supply them through the project's
  established secret mechanism.
- Make secret settings identifiable: mark their entries as secrets in configuration comments, or place them in
  a separate file clearly designated for secret configuration. Use references or placeholders for their values.
- Distinguish a secret value from a path or reference to it; the reference is not necessarily secret.
