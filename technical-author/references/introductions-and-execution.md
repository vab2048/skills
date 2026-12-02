---
description: >-
  Read when introducing a component or procedure. Shows how to explain responsibility, inputs, outputs,
  prerequisites and execution lifecycle.
---

# Introductions and execution

Introductions establish what a component does, how execution begins and what it produces. Separate required setup
from runtime behavior so readers can understand both before following operational instructions.

## Example 1: Responsibility, outputs and lifecycle

Both examples show an introductory comment at the top of a file, class or module.
Python docstring syntax is used for illustration; the writing principles apply across languages.

Before:

```python
"""Prepares worker configuration."""
```

After, at the same location:

```python
"""Writes the worker configuration (`worker-config.yml`) and token-only file (`worker-token`) to persistent storage.

NOT INTENDED FOR DIRECT EXECUTION.
`WorkerBootstrap` calls `prepare_worker(...)` on the worker machine before starting the worker process.
`register_worker.py` creates the registration on the server and exports a credentials JSON file containing
the server URL, worker UUID and authentication token. Its path is supplied as `registration_json_path`.
This module reuses that registration.

Processing:
1. Validate inputs and create the persistent storage directory if needed.
2. Validate and reuse `worker-registration.json` from storage. If absent, validate and copy the exported JSON
   there. An invalid persisted file causes failure rather than replacement.
3. Write the token from the persisted JSON to `worker-token`.
4. Copy `worker-settings-template.yml` to `worker-config.yml` and add the URL, UUID and token-file reference.
   Regenerate both runtime files on each call, retaining the saved registration.
"""
```

The introduction names responsibility, caller, execution location, outputs and the companion component's export.
The ordered summary distinguishes retained state from regenerated files and identifies failure behavior.
Pair concepts with filenames and distinguish a file, its format, contents and path:

| Ambiguous name    | More precise name          |
|-------------------|----------------------------|
| `credentialsFile` | `registrationJsonFilePath` |
| `output`          | `outputFilePath`           |
| `saveCredentials` | `writeRegistrationJson`    |

## Example 2: Prerequisites and execution

Before:

```text
Run the monthly report after configuring the worker. The reports queue handles it and writes the results.
```

After, an operational procedure's introduction:

```markdown
Generates `invoice-totals.csv` from `invoice-export.json` for the requested billing month.

Prerequisites:

- The reporting worker has been started on the reporting machine and subscribed to the `reports` queue.
- `invoice-export.json` has been placed in the worker's input directory for the requested month.

Execution:

- The monthly schedule or an operator submits a report request with the billing month.
- `queue: reports` routes the request to the reporting worker, which processes it on the reporting machine.
- The worker reads the export and writes invoice IDs and totals to `invoice-totals.csv` in its output directory.
- A failed read or conversion fails the request. The worker records the failure and leaves any previous
  successful report unchanged.

See `monthly-report-runbook.md` for submission commands, output checks and recovery steps.
```

State prerequisites as completed conditions, then explain triggers, routing, execution location, observable
results and failures. Connect configuration syntax to behavior. A runbook link complements the local explanation;
section names and ownership wording should fit the document.
