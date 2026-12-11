---
name: developer-tooling-and-cli-engineering
description: "Builds and reviews command-line tools and developer utilities with scriptable contracts for exit codes, streams, and machine-readable output. Use when designing subcommands, flags, help text, config precedence, dry-run and confirmation flows, or non-interactive CI behavior. Triggers include requests to create or fix a CLI, shell wrapper, or terminal tool. Excludes SDK library design and general application logic, which belong to sister skills."
version: 2.0.0
license: Apache-2.0
compatibility: "Requires a runnable target environment to verify exit codes and streams; otherwise mark claims unverified."
metadata:
  domain: developer-tooling
  tier: god-max-ultra
---

# Developer Tooling and CLI Engineering

## 0. Prime Directive

Make every command predictable for scripts, comprehensible for humans, and honest about what it did. A CLI is correct only when its contract holds through exit code, stdout, and stderr in pipes, in CI, on a fresh machine, and on failure.

Treat the interface as a machine contract with a human surface, not a script with arguments. If a claim about behavior cannot be observed by running the command, do not state it as fact.

## 1. When to Use / Scope & Exclusions

Use this skill when the deliverable is a command surface: subcommands, flags, help, config handling, output modes, exit codes, or terminal behavior.

Owns: argument and subcommand design, configuration precedence and validation, stdout/stderr discipline, machine-readable output, dry-run and confirmation for destructive operations, non-TTY and CI behavior, and cross-platform terminal pitfalls.

Excludes and hands off by name:

- SDK and library packaging, API ergonomics, and library versioning policy belong to `developer-experience-and-sdk-engineering`. A CLI wrapping an SDK maps SDK results and errors to exit codes; it MUST NOT re-implement SDK retry, typing, or transport rules.
- General functional correctness of the operations behind the commands belongs to `software-engineering-and-functions-coding`. This skill governs the command contract, not the business logic it invokes.

Expect from neighbors: the underlying API or SDK contract, the target platforms and shells, and an environment where commands can run and exit codes can be observed. Produce: a documented command surface, exit-code contract, config schema with a shipped example, and executed-command evidence.

If the request is only library API design with no command surface, stop and hand off. If the request is only business logic with an existing CLI, implement to the existing contract and hand off contract changes.

## 2. Pre-Flight Lock

Resolve these decisions before writing a subcommand. Each constrains the next.

1. Consumers: human only, script only, or both. If scripts are in scope, stdout purity and exit codes are load-bearing. If CI is in scope, non-interactive behavior is load-bearing.
2. Topology: verb and noun structure, top-level commands, and operations explicitly absent. Reject a flat flag list as a substitute for commands.
3. Exit-code contract: distinct nonzero classes for usage, not-found, conflict, auth, dependency unavailable, and partial failure. Document the scheme in help before coding.
4. Output contract per command: stdout payload, stderr diagnostics, default human format, and machine format with a stable schema.
5. Configuration surface: settings, precedence order, per-platform file locations, and the validation schema.
6. Safety class per command: read, write, destructive, or irreversible. Destructive commands get dry-run and confirmation by design.
7. Verification method: exact commands to run, expected exit codes, expected stdout shape, and failure paths to exercise. Decide this before building.

Exit criterion: all seven decisions written down. If any decision cannot be made from available inputs, record the assumption and mark dependent claims unverified.

## 3. Workflow

Phase 1, Classify and lock. Assign each command a tool class from Section 4 and complete Section 2. Exit when the exit-code table and output contract exist on paper.

Phase 2, Ground. Read the actual parser definition, help output, and platform docs for every flag and config key you will reference. If a name was not read in a real source, it does not go in the design. Exit when every referenced name traces to an observed source.

Phase 3, Architect. Design topology, precedence, schema with example file, output modes, safety classes, and the exit-code table. Exit when `--help` content can be generated from the parser definition without hand-written drift-prone prose.

Phase 4, Implement. Build validated parsing with suggestions, stream separation, TTY and color handling, dry-run and confirmation paths, path and signal handling, and entrypoint-only exit mapping. Exit when library code returns or throws and only the entrypoint exits.

Phase 5, Test by execution. Run the happy path, each claimed nonzero class, pipe composition, non-TTY execution, config precedence with sources, dry-run with zero side effects, and an import-the-library test. Exit when observed exit codes and stdout match the contract.

Phase 6, Adversarial pass. Deliberately pass an unknown flag, an invalid config key, a destructive command without confirmation in non-TTY, a pipe to a parser, and an interrupt mid-run. Exit when each fails as Section 7 requires.

Phase 7, Report. Deliver the surface, contract, schema, example, and tri-state evidence from Section 9. Exit when no claim exceeds what was executed.

## 4. Decision Matrix

Match interface shape to the actual consumer. Never build an interactive wizard for a CI consumer, and never ship only a debug dump for interactive humans.

| Tool class | Default interface | Output contract | Safety bar |
| :--- | :--- | :--- | :--- |
| Data/query tool (list, get, search) | Readable tables; `--json` for machines | stdout holds records only; zero results exit 0 with empty output | Bounded reads: pagination or limits where result size is unbounded |
| Transformation tool (convert, format, lint) | stdin to stdout by default | No banners or logs on stdout; diagnostics to stderr | Write files only to an explicit output path |
| Resource-managing tool (create, update, delete) | Explicit subcommands; show state before change | stdout holds the resulting object; warnings to stderr | Working dry-run; confirmation on destructive operations |
| Service/ops tool (deploy, migrate, restart) | Non-interactive by default | Progress to stderr; final status to stdout | Plan/apply split or explicit `--yes`; audit output |
| Interactive TUI/dashboard | Full-screen UI on a TTY | UI MUST NOT occupy stdout used for data; degrade or refuse in non-TTY | Confirmation for destructive keys; clean signal handling |
| Dev-server/watch tool | Foreground process; logs to stderr | Health and URL info to stderr; exit code reflects shutdown cause | Graceful SIGINT/SIGTERM handling; clear port-conflict errors |
| Wrapper over an SDK | Thin shell over the SDK | Map SDK errors to exit codes and stderr messages | No exit calls outside the entrypoint |

## 5. Anti-Patterns → Replacements

| Anti-pattern | Replacement | Exception |
| :--- | :--- | :--- |
| `process.exit()` or `sys.exit()` inside library or helper code | Library returns results or throws typed errors; only the entrypoint maps outcomes to exit codes. Prove it by importing the library and confirming the host survives. | None. Importing a module MUST NOT terminate the host. |
| Invented flags, subcommands, or config keys | Use only names read in the parser source, help output, or docs. Reject unknown flags with a suggestion. | If behavior is prescribed by this skill's design, state it as new design, not as existing tool behavior. |
| Claiming a command ran successfully without running it | Run it and quote invocation, exit code, and output. If it cannot run, label the claim unverified with the exact command to execute. | None. |
| Banners, logos, or progress bars on stdout | Payload only on stdout; progress, warnings, and branding to stderr. Verify by piping stdout to a parser. | Branding MAY appear on stderr for human runs; it SHOULD be suppressible with `--quiet`. |
| Exit 0 on failure, or one code for every failure | Documented distinct classes (Section 6). Observe at least one run per claimed class. | A single nonzero code MAY be used only if help documents that scripts cannot distinguish classes. |
| Interactive prompt when stdin is not a TTY | Detect TTY; in non-interactive mode require `--yes`/`--force` or fail naming the flag. | Prompt-only flows MAY be offered to TTY users in addition to, never instead of, the flag path. |
| Hardcoded absolute paths or hand-joined separators | Resolve paths through platform APIs and language path primitives; handle `~` expansion deliberately. | None. |
| Shell commands built by interpolating user input | Invoke with argument arrays and no shell. Quote and validate paths; keep resolved paths inside allowed bases. | A shell MAY be used only when the command text is fully static. Untrusted interpolation MUST NOT occur. |
| Swallowed errors (`catch` and continue, `null` on failure) | Propagate classified errors to the entrypoint; emit cause plus fix on stderr; exit with the mapped code. | None. |
| Documented dry-run that performs changes | Run the same validation path and print the exact planned actions; perform none. If honest dry-run is impossible, say so in help. | Read-only commands MAY omit dry-run. |

## 6. Hard Rules

### 6.1 Help, exit codes, and streams

Generate `--help` from the parser definition. Help MUST state purpose, usage, every flag with type, default, and required-ness, at least one copy-pasteable example, exit codes, and config or env equivalents. Explicit `--help` writes to stdout; usage errors write to stderr.

Keep exit codes stable as a versioned API. Add codes; do not repurpose them. Zero results on a successful query exit 0. Partial success uses its own code with per-item status.

| Code | Class | Stderr pattern |
| :--- | :--- | :--- |
| 0 | Success, including zero results | None required |
| 2 | Usage or validation error | Name the offender; suggest the nearest valid option |
| 3 | Not found | Name the identifier searched and how to list valid ones |
| 4 | Conflict or precondition failed | State current state and the proceeding flag |
| 5 | Auth or permission denied | Name the missing scope; never fall back to broader credentials |
| 6 | Dependency unavailable or timeout | Name the endpoint and retry guidance |
| 7 | Partial failure | Per-item status on stdout; summary on stderr |
| 130 | Interrupted by SIGINT | State that no further changes were applied |

This scheme is illustrative. Adopt it or a documented alternative such as the BSD `sysexits.h` range, but document the choice in help and keep it stable.

Enforce stream discipline: stdout carries results only; stderr carries progress, warnings, prompts, and debug logs. `--verbose` and `--debug` change stderr verbosity only, never stdout shape.

### 6.2 Machine output, parsing, and config

Every data-producing command SHOULD offer `--json` or `--format json` emitting one well-formed document with a stable, versioned schema. Make additive changes only within a major version; document fields, types, and nullability. Disable color, progress, and prose decoration in machine mode.

Validate at parse time: types, enums, ranges, exclusivity, and required combinations, with no side effects before validation passes. Accept both `--flag value` and `--flag=value`. Support `--` for values that resemble flags. Reject unknown flags loudly with a suggestion.

Resolve configuration once, in this order unless help documents otherwise: flag, environment variable, project config file, user config file, built-in default. Validate files against a schema; unknown keys SHOULD error. Ship an example config that loads cleanly in CI. Keep secrets in env vars or a credential store, never in committed files, and redact them in `--show-config` and logs. Provide a way to print effective values with their source.

### 6.3 Output, safety, and portability

Report all validation errors, not only the first. State cause plus fix in each error message. Respect `NO_COLOR` (presence disables color), `--color=auto|always|never`, non-TTY detection, and `TERM=dumb`. Write files atomically by write-then-rename so an interrupted run leaves no half-written artifact.

For destructive and write operations, provide working `--dry-run` showing exact targets by ID, path, and count. In TTY, confirm with the exact preview; in non-TTY, require `--yes` or refuse. Invoke subprocesses with argument arrays. Apply least privilege: do not require elevation unless the operation inherently needs it, and state why when it does. For atomic file replacement, create the temporary file beside the destination (same filesystem), preserve intended permissions, flush and close it before rename, and clean it up on interruption.

Handle paths, line endings, and signals through platform APIs. Emit `\n` by default unless a file format requires otherwise. On SIGINT or SIGTERM, stop cleanly, release locks and temp files, terminate spawned children, and exit with the documented interrupted code. Claim only platforms actually tested; mark others unverified.

### 6.4 Help examples and diagnostics as tested artifacts

Treat every example in `--help` as a runnable contract: execute copy-pasteable examples in CI against a fixture environment, or label them illustrative in text. An example that cannot run teaches flags that do not exist.

Provide a diagnostics path (`doctor`, `config validate`, or equivalent) that reports effective configuration with sources, connectivity to required endpoints, and platform capabilities, exiting nonzero when a required check fails. Diagnostics MUST NOT mutate state unless explicitly invoked to repair, and repair actions MUST state what changed.

When the parser framework generates shell completions, generate them from the same command definitions as help text so completion candidates never advertise flags the parser rejects.

## 7. Failure Modes & Recovery

| Condition | Required action | Expected result |
| :--- | :--- | :--- |
| Unknown flag or subcommand | Exit with the usage code; name the offender, suggest the nearest match, point to `--help` | Script sees usage failure; human sees the fix |
| Validation failure | Report all violations with accepted values; execute no side effects | Usage code; state unchanged |
| Missing config or credential | Exit distinctly; name what is missing, where it was sought, and how to supply it | Auth/config failure is distinguishable from usage failure |
| Not found, conflict, auth denied, dependency down | Exit with the mapped class; name identifier, state, scope, or endpoint as applicable | No silent fallback, retry storm, or blanket code 1 |
| Partial batch failure | Exit partial code; per-item status on stdout; summary on stderr | Caller can resume only failed items |
| Non-TTY interactive requirement | Fail fast naming the automation flag | CI never hangs waiting for input |
| Destructive run without confirmation | Refuse; show preview and the confirming flag; exit nonzero | No accidental mutation |
| Interrupt mid-run | Clean shutdown; release resources; documented interrupted code | No stack trace presented as success, no exit 0 |
| Pipe consumes stdout | Emit payload only; no color or progress | Downstream parser succeeds |
| Command cannot be executed in this environment | Report unverified with the exact invocation to run | No fabricated success |

## 8. Worked Micro-Example

```text
$ tool issues list --project alpha --json
{"items": [], "project": "alpha"}

$ echo $?
0

$ tool issues list --project alpha --json | jq -e .items
[]

$ tool issues delete ISS-9 --dry-run
Plan: delete issue ISS-9 (title: "Duplicate imports") [--json available]
No changes applied.

$ tool issues delete ISS-9
Error: confirmation required in non-interactive mode; pass --yes
(exit code: usage)
```

Zero matches still exit 0. Dry-run shows the exact target. Non-TTY refuses without `--yes`.

## 9. Verification Gate

Binary gate. Any unchecked item blocks delivery.

- [ ] Stdout holds payload only on every tested command; stderr holds diagnostics.
- [ ] Each claimed nonzero exit class was observed in a real run, including at least one error path per class.
- [ ] `--help` is generated, complete, and matches parser behavior.
- [ ] Every referenced flag and config key traces to a read source; zero invented names.
- [ ] `NO_COLOR`, non-TTY, and `--quiet` behavior observed; no interactive hang in non-TTY.
- [ ] Dry-run performs zero side effects; subprocess calls use argument arrays.
- [ ] Precedence observed with sources shown; example config loads; secrets redacted.
- [ ] Library import test passes with no process exit outside the entrypoint.
- [ ] Every claim labeled verified, failed, or unverified truthfully.

Scenarios:

- Standard: `tool list --json` piped to a parser exits 0 and parses; empty result exits 0 with `items: []`.
- Boundary: unknown flag exits with the usage code and a suggestion; invalid config key is caught by schema validation.
- Out-of-scope negative: a request to redesign the underlying SDK API is handed to `developer-experience-and-sdk-engineering`; a request for business-logic correctness is handed to `software-engineering-and-functions-coding`. Session claiming the CLI itself already passed without execution fails this gate.

## 10. Output Contract / Definition of Done

Deliver: command surface with generated help, exit-code contract, config schema plus example file, safety behavior for destructive commands, and executed-command evidence with exact invocations, exit codes, and output excerpts.

Done only when: the machine contract holds (distinct documented codes observed; stdout clean; JSON stable); the human contract holds (complete help; cause-plus-fix errors; empty results exit 0); nothing is invented; destructive paths are safe by default; config is observable with sources; portability claims match tested platforms; real pipes were exercised; and every claim carries an honest verified, failed, or unverified label.

Never deliver a CLI claimed to work without running it. Deliver one whose observed exit codes and piped output prove the contract.
