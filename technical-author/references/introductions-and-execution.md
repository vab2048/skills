---
description: >-
  Read when introducing a component or procedure. Shows how to explain responsibility, inputs, outputs,
  prerequisites and execution lifecycle.
---

# Introductions and execution

Use these examples to explain what a component or procedure does, what it needs and what happens when it runs.

The code comments use Python docstring syntax for illustration; the writing principles apply across languages.

## On introductions

- Explain responsibility, relevant inputs and outputs, and how execution begins.
- Separate required setup from runtime behavior so readers understand both before following operational steps.

## Example 1: Responsibility, outputs and lifecycle

These comments appear at the top of a file, class or module.

Before:

```python
"""Prepares worker configuration."""
```

After, at the same location:

```python
"""Writes the worker configuration (`worker-config.yml`) and token-only file (`worker-token`)
to persistent storage.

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

- Name the responsibility, caller, execution location and outputs.
- Explain what other components supply and how this component uses it.
- Use an ordered summary when it helps the reader follow the sequence of operations.
  - Include important details such as what is reused, recreated or happens on failure where relevant.
- Make vague descriptions concrete by naming the thing they refer to.
  - For example, replace "prepares the configuration" with "writes the worker configuration (`worker-config.yml`)".
- When describing files, distinguish the file itself, its format, its contents and its path.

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

- In a prerequisites section, describe what must already be true before the procedure begins.
  - For example, write "The reporting worker has been started" rather than "Start the reporting worker".
- Explain what starts the work, where it runs, what the reader can observe and what happens if it fails.
  - For example, explain that a schedule submits the report request, the reporting worker processes it, and a
    failed conversion leaves the previous report unchanged.
- Explain how relevant configuration determines what happens during execution.
  - For example, explain that `queue: reports` routes the request to the reporting worker.
- Include the context needed to understand the procedure before linking to detailed operational instructions.
  - For example, explain what generates the report and where it is written; link to the runbook for submission
    commands and recovery steps.
- Choose headings and descriptions of who performs the work to suit the system being documented.
  - For example, use "Prerequisites" and "Execution" where helpful, and name the reporting worker as the component
    performing the work.
