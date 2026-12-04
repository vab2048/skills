---
description: >-
  Read when explaining permissions or access boundaries. Shows how to identify permitted operations,
  affected resources and scope.
---

# Permissions and scope

Use this example to make descriptions of permissions and access boundaries clear and precise.

The example uses Java documentation syntax and AWS resources for illustration; the principle applies across
languages and permission systems.

## On permissions and scope

- Name the permitted operations and connect each to the resources and scope it applies to.
- Identify who receives or uses the permissions so readers can assess the granted access.
- Explain the access concealed by broad permission labels.
  - For example, "build-control" does not say whether a runner can start, inspect or stop builds, or which projects
    it can access.

## Example 1: Making permitted operations and scope explicit

Before:

```java
/// Creates an IAM user with source-upload, configuration-read, build-control, and log-read permissions.
```

After:

```java
/// Creates an IAM user for a CI/CD runner to upload repository ZIPs to the shared S3 bucket, read the bucket name
/// and assigned CodeBuild project name from SSM Parameter Store, start, check, and stop builds in that project,
/// and read build output from its CloudWatch log group.
```
