---
description: >-
  Read when writing code comments. Shows how to explain behavior and reasoning, place supporting detail
  and make failures and limits clear.
---

# Code comments and transformations

Explain where a value comes from, how it changes and where it goes. Put the function's responsibility and limits in
its introductory comment, and explain unfamiliar mechanics beside the operation that performs them. The examples
below show how to divide that explanation.

The examples use Bash, Python and Java syntax for illustration; the writing principles apply across languages.

## Example 1: Following a value through a transformation

Before:

```python
# Read the token, add the connection values and save the JSON.
```

After, function comment:

```python
"""Writes the URL, token and optional worker UUID to `output_json_file_path`.
Receives the URL, UUID and destination path as parameters; reads the token from the supplied `token_input` stream.
The caller supplies standard input as that stream, keeping the token out of process arguments.
Called before registration to preserve the token for recovery, then after success to include the UUID.
"""
```

Immediately beside the transformation:

```python
# The caller passes standard input as `token_input`. Its `read()` method reads the token text as one string.
# In the dictionary, the `token` key receives that string; the URL and optional UUID come from parameters.
# `json.dump` serializes the dictionary as JSON and writes it to the file opened at `output_json_file_path`.
```

Follow the value from source to representation and destination, identifying input channels separately. Use
explicit syntax when it clarifies the explanation; preserve behavior when expanding shorthand.

## Example 2: Separating responsibility from mechanics

Method header comment:

```java
// Copies `worker-settings-template.yml` to `worker-config.yml` and appends settings from `worker-registration.json`.
// References `worker-token` through `token_url`; the authentication token is not written into `worker-config.yml`.
```

Beside path resolution:

```java
// The `dataDirectory` parameter may be relative, such as `./data`. Resolve it against the working directory so
// the generated token-file URI identifies the file regardless of the worker process's working directory.
// For example, `./data` supplied from `/workspace` produces `file:///workspace/data/worker-token`.
```

Immediately before serialization:

```java
// Read the URL and UUID from `worker-registration.json`; the `tokenFileUrl` parameter supplies the file reference.
// Serialize the connection as JSON, which YAML accepts, so quotes and other special characters remain values.
// Append the result after `server:` in `worker-config.yml`. The authentication token is excluded from this object.
```

The header states responsibility and limits; local comments explain mechanics. The path example names the input,
its interpretation context and resulting output. The serialization comment explains the representation and
security boundary. Keep deployment invariants beside the configuration they explain.

## Mechanics, rationale and limits

Explain syntax and calculations when they answer a reader's question about behavior, security or a requirement.

### Example 3: Reporting errors through a separate output channel

```bash
# Reports an error separately from stdout, which the caller may capture as the worker UUID.
fail() {
    # "$1" is this function's first argument: the error message supplied by its caller.
    # `>&2` redirects `echo`'s output to file descriptor 2 (stderr), rather than descriptor 1 (stdout).
    echo "$1" >&2
    # Exit with status 1 to signal failure and stop execution in this shell.
    exit 1
}
```

Explain which operation stops on failure and how the failure reaches its caller.

### Example 4: Explaining rounding behavior and precision limits

```java
// Round invoice amounts to two decimal places using `HALF_EVEN`.
// When a value lies exactly halfway between two results, choose the one whose last retained digit is even:
// `12.345` becomes `12.34`, while `12.355` becomes `12.36`.
// Otherwise, round to the nearest two-decimal value: `12.343` becomes `12.34`, and `12.347` becomes `12.35`.
// This rounds the supplied decimal; it does not repair precision already lost through floating-point conversion.
return amount.setScale(2, RoundingMode.HALF_EVEN);
```

### Example 5: Explaining a generated value's format

A short helper gives a format requirement and its rationale a home:

```python
import secrets

def generate_worker_token():
    """Generates the 40-character hexadecimal secret required by the worker API.
    `token_hex(20)` generates 20 random bytes and encodes each as two hexadecimal characters.
    """
    return secrets.token_hex(20)
```

## Example 6: Explaining validation failures and limits

Each error identifies the input, problem and remedy:

```text
serverUrl must not be empty; supply the URL the worker will connect to.
outputFilePath already exists; choose a new path to avoid overwriting an existing credentials JSON file.
```

Put the check's boundary beside the check:

```java
// Checks basic URL formatting; does not verify the hostname or test network connectivity.
```

Group input-specific checks in a named validation method, using focused helpers for complex checks.
`validateInputFilesAreReadable` names the actual check more clearly than `validatePrerequisites`.
