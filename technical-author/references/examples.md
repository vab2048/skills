# Accepted writing patterns

These examples come from explicit user corrections and accepted wording. Adapt their explanatory shape
to the current subject. Forgejo behavior and issue status are historical illustration, not facts to
reuse without checking the target version. The comments are instructional examples, not complete scripts.

## A tangible outcome and precise nouns

An opening such as “Create one runner registration” gives less information than the accepted form:

```bash
# Creates a Forgejo Actions runner registration in the supplied scope and exports a credentials JSON file
# containing the server URL, runner UUID and authentication token.
```

“Creates” states the script's responsibility. “Credentials JSON file” identifies both the artifact and
format; the next line identifies its contents. Use the current file if the user has since refined it.

In this example, the credentials JSON file contains the URL, UUID and token. A separate token-only file
is generated during runner setup and referenced by `token_url`. Calling both “credentials” obscures their
different contents and uses. Naming helps carry the explanation:

| Ambiguous name | More precise name |
| --- | --- |
| `credentials_file` | `credentials_json_file_path` |
| `OUTPUT_FILE` | `OUTPUT_FILE_PATH` |
| `save_runner_credentials` | `save_runner_credentials_json_file` |

Choose equivalent domain names in other artifacts. A name change is an implementation change and must
fit the task's scope.

## An argument's function and constraints

“OUTPUT_FILE: Path outside Git” mixes storage policy into the argument's role. The accepted help separates
those concerns:

```text
OUTPUT_FILE_PATH Path for the exported credentials JSON file; must not already exist.
                 Relative paths are resolved against the working directory where you invoke the script.
```

Document secret-storage guidance separately. Name the execution location explicitly when it matters:
“on the machine hosting the Forgejo server container” resolves ambiguity left by “on the server host,
locally or SSH.”

## A causal explanation of a transformation

The earlier jq draft defined flags in a loose sequence:

```bash
# Read the piped token from stdin: --raw-input treats it as text, and --slurp reads it as one string.
# In the jq expression, `.` is that input string; `token: .` writes it into the JSON token field.
# --arg supplies the URL and UUID separately; redirect the resulting JSON to the supplied file path.
```

The user explicitly accepted this replacement:

```bash
# The caller pipes the runner token into this function through stdin. jq reads it using --raw-input
# (treat input as text, not JSON) and --slurp (read all input as one string).
# Within the jq expression, `.` refers to that string, so `token: .` puts the piped token into the JSON.
# The URL and optional UUID come from --arg. The resulting JSON is written to credentials_json_file_path.
```

This follows the value: caller -> stdin -> raw text -> one string -> `.` -> JSON field -> file path.
It also explains where the other values enter. Prefer readable long options when authoring examples,
such as `--raw-input --slurp` and `--interactive`. Preserve behavior when changing executable options.

The function's separate summary explains its responsibility and lifecycle:

```bash
# Writes the server URL, token and optional runner UUID to the supplied credentials JSON file path.
# Receives the token piped in through stdin, keeping it out of host process arguments.
# Called before registration to preserve the token for recovery, then again after success to include the UUID.
```

The detail earns its place by explaining two calls and their recovery purpose. It is not a requirement
to make every function comment this long.

## Multiple input and output channels

```bash
# Registers the named runner in the supplied scope with the running Forgejo server container.
# Takes the runner name, scope and container name/ID as arguments; receives the secret piped in through stdin.
# Returns the registration UUID on stdout, or exits with an error if registration fails.
```

This distinguishes the arguments, stdin and stdout. “Pass the credentials” leaves all three unclear.
For Bash, check failure claims against the actual calling context: command substitution runs in a
subshell, and `set -e` does not promise to terminate every surrounding context.

## Explain an upstream mismatch and its workaround

The rejected shorthand, “--secret-stdin is a string option: its value is ignored, but it must be supplied,”
states a quirk without making its logic clear. The accepted explanation was:

```bash
# --secret-stdin tells Forgejo to read the secret from stdin, but is defined as a string option rather
# than a boolean flag. This means the CLI requires an argument value even though it never uses it.
# We pass =dummy solely to satisfy that requirement; the actual secret is piped in through stdin.
# We raised https://codeberg.org/forgejo/forgejo/issues/15351 to have this corrected in a future release.
```

The sequence is intended operation -> mismatched definition -> CLI consequence -> necessary workaround
-> actual secret source. `dummy` makes the ignored value evident. Verify current behavior and issue
status before adding this workaround to another artifact; keep historical wording accurate in context.

## Explain mechanics when the user needs them

The user requested these details explicitly. Retain that substance when editing the relevant comments.

```bash
# Report an error separately from stdout, which the caller may capture as the runner UUID.
fail() {
    # "$1" is this function's first argument: the error message supplied by its caller.
    # `>&2` redirects echo's output to file descriptor 2 (stderr), rather than descriptor 1 (stdout).
    echo "$1" >&2
    # Exit with status 1 to signal failure and prevent execution from continuing with incomplete results.
    exit 1
}
```

```bash
# `umask` means user file-creation mode mask: it REMOVES permissions when creating files and directories.
# The three octal digits represent `user`, `group`, and `others`, in that order.
# In 077, 0 removes no owner permissions; each 7 removes read (4), write (2), and execute (1) for
# the group and others. Normally files get 600 (owner read/write), and directories get 700 (owner read/write/enter).
# This protects credentials from other ordinary users on the server; it does not prevent root from reading them.
```

The permissions explanation has a concrete boundary. In the source task, Linux mock checks produced
mode 600 while Git Bash on Windows reported 644 despite `chmod 600`. That is a material limitation for
claims of universal owner-only protection, not a reason to append generic security warnings everywhere.

A short extracted helper can give a format requirement and its rationale a clear home:

```bash
# Generates a runner token matching Forgejo's requirement for a 40-character hexadecimal secret.
# OpenSSL generates 20 random bytes and encodes each as two hexadecimal characters, producing exactly
# the length and format Forgejo requires.
generate_runner_token() {
    openssl rand -hex 20
}
```

## Surgical validation messages

Each error identifies the argument, the problem and the remedy:

```text
NAME must not be empty; supply the runner name to display in Forgejo.
SERVER_URL must not be empty; supply the Forgejo URL the runner will connect to.
OUTPUT_FILE_PATH already exists; choose a new path to avoid overwriting an existing credentials JSON file.
```

Keep the message understandable. Put the check's boundary in the nearby comment:

```bash
# Check basic URL formatting only; this does not validate the hostname or test network connectivity.
```

For a script's validation structure, one `validate_script_arguments` function can provide argument-specific
messages, with focused helpers for complex checks. `validate_required_binaries_are_present` names the
actual prerequisite more clearly than `validate_prerequisites`.

## Structure and formatting choices to use when they fit

- A question-led executive summary can put top-level `Q:` and `A:` at the same indentation. Supporting
  questions can be sub-bullets with answers beneath them, without adding Q/A labels at every depth.
- An experiment's goals can have achieved/conclusion sub-bullets linked to the actual case-study heading.
  Workflow filenames can appear as individually linked nested bullets beneath experiment entries.
- A Decisions/Discussions section can use an ordered one-line index and nearby `Discussion:` or `Decision:`
  sections. Reuse the document's chosen arrangement rather than introducing another ADR format.
- A what/why/how conversion preserves the original procedure under how, including useful warnings.
  Put commands in fenced `bash` blocks, with no blank line immediately after the opening fence.
- Put ASCII diagrams and key trees in fenced verbatim blocks. Inside Bash comments, prefix both the
  opening and closing Markdown fences with `#`, retain indentation, and use exactly three backticks.
- Keep arbitrary YAML connection keys unchanged and explain them beside the keys when needed. Put the
  server-side association explanation at the indentation of the values it describes.
- For instructions divided into phases, the user has used `Phase 1/4 (4 Steps): ...` and restarted ordered
  numbering per phase. Apply this when following that structure, rather than imposing it on all runbooks.

These are available patterns, not defaults for every artifact. Read the current reference document first.
