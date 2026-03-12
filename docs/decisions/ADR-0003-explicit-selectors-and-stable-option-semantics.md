# ADR-0003: Explicit Selectors And Stable Option Semantics

Date: 2026-03-12
Status: Accepted

## Decision

Use explicit selector options with fixed meaning across all commands:

- `--project` always means project root
- `--workspace` always means workspace root
- `--env` always means env directory

Use shared resolve option names and semantics everywhere they appear.

## Alternatives Considered

1. Keep command-local meanings for generic names like `--path`.
2. Keep heavy ambient discovery and only occasional explicit paths.
3. Adopt explicit selectors and shared semantics globally.

## Why Option 3 Won

- reduces ambiguity in CLI and bindings
- removes command-specific parameter renaming
- improves testability and embedding behavior

## Consequences

CLI:

- option names are longer but stable.
- command help is more explicit.

Rust:

- selectors become typed `ProjectRef`, `WorkspaceRef`, `EnvRef` inputs.

Python:

- predictable keyword names (`project=`, `workspace=`, `env=`).

Java:

- clear options object fields without per-command reinterpretation.
