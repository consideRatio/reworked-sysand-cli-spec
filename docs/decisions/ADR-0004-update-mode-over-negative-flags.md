# ADR-0004: Replace Negative Side-Effect Flags With UpdateMode

Date: 2026-03-12
Status: Accepted

## Decision

Replace side-effect control booleans (`--no-lock`, `--no-sync`, `--no-deps`) with explicit positive enums:

- `--update <manifest|lock|sync>`
- `--dependency-mode <all|none>`

## Alternatives Considered

1. Keep existing negative booleans.
2. Keep booleans but rename to positive flags per command.
3. Use shared enums for mode selection.

## Why Option 3 Won

- prevents contradictory boolean combinations
- improves readability in bindings
- scales without adding new boolean parameters

## Consequences

CLI:

- side effects are explicit and composable.
- less ambiguity in help output.

Rust:

- typed enums (`UpdateMode`, `DependencyMode`) replace boolean clusters.

Python:

- readable keyword arguments (`update=UpdateMode.SYNC`).

Java:

- avoids long boolean-heavy method signatures.
- natural fit for enum setters in options builders.
