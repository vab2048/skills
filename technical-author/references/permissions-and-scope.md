---
description: >-
  Read when documenting permissions or access boundaries. Shows how to replace compressed permission labels
  with explicit operations, resources and scope.
---

# Permissions and scope

Permission summaries can sound precise while concealing the access they grant. Labels such as "build-control"
do not tell the reader whether a runner can start, inspect or stop builds, or which projects it can access.
Name the permitted operations and connect each to the resources and scope it applies to, so the reader can
assess the granted access.

The example uses Java documentation syntax and AWS resources for illustration; the principle applies across
languages and permission systems.

## Example 1: Making permitted operations and scope explicit

Before:

```java
/// Creates an IAM user with source-upload, configuration-read, build-control, and log-read permissions.
```

After:

```java
/// Creates an IAM user for a CI/CD runner to upload repository ZIPs to the shared S3 bucket, read the bucket name and
/// assigned CodeBuild project name from SSM Parameter Store, start, check, and stop builds in that project, and read
/// build output from its CloudWatch log group.
```
