# ADR-0005: Rust Operation Model Is Canonical

Date: 2026-03-12
Status: Accepted

## Decision

Define a canonical Rust operation catalog first, then project CLI, Python, and Java directly from it.

## Alternatives Considered

1. Keep CLI behavior as primary and adapt bindings manually.
2. Define independent language-specific APIs around existing core calls.
3. Make Rust operation modules and types canonical.

## Why Option 3 Won

- preserves one source of truth
- reduces drift across language surfaces
- creates a stable boundary for future generation

## Consequences

CLI:

- parser layer becomes thinner and mostly maps args to operation inputs.

Rust:

- explicit `Input`, `Options`, `Result`, and `SysandError` types become required.

Python:

- wrappers are projection logic, not re-implementation.

Java:

- JNI layer maps typed models directly, reducing custom translation logic.
