# Human-in-the-Loop Ledger (HITL.md)

Project: LogCruncher (Team-built CLI Log Analyzer)

## Bring the human in for
- Modifying or adding CLI flags that change public command interfaces.
- Upgrading dependencies that have breaking changes or Node version bumps.
- Changing the structured output format (JSON schema/keys).
- Adding new telemetry or reporting integrations.

## Rulings

### 2026-06-09: Require JSON output format by default
An agent proposed switching the default console output to pretty-printed human-readable tables, making JSON optional. The human ruled that JSON must remain the default output format to avoid breaking downstream scripts. Tables are permitted only when the `--pretty` flag is explicitly passed.

### 2026-05-24: Standardize on Node.js native test runner
A developer asked to install Vitest to simplify snapshot testing. The human ruled that the project must use the native Node.js test runner (`node:test`) to avoid adding unnecessary devDependencies. This applies to all current and future test suites.

### 2026-05-10: Write warning logs to stderr instead of stdout
We found that writing warnings via console.warn polluted the stdout pipeline for piped commands. The human ruled that all warning and error logs must be written to stderr using `process.stderr.write` (superseding the 2026-04-18 ruling). Stdout is reserved exclusively for the structured analysis output.

### 2026-04-18: Use simple console.warn for errors (Superseded by 2026-05-10)
An agent suggested importing the `pino` logging library to handle debug output. The human ruled to keep the CLI lightweight and use native `console.warn` for warning outputs.
