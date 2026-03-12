# ADR-0006: Python And Java Projection Contract

Date: 2026-03-12
Status: Accepted

## Decision

Adopt a strict projection contract:

- Python mirrors Rust namespaces with snake_case functions and keyword-only optional params.
- Java mirrors Rust namespaces via API objects and options builders.
- both surfaces preserve Rust error codes and operation boundaries.

## Alternatives Considered

1. Keep current mixed module-level helper style per language.
2. Flatten everything into one top-level API per language.
3. Keep namespace projection with language-idiomatic naming and options handling.

## Why Option 3 Won

- preserves discoverability by command path
- avoids ad hoc naming exceptions
- keeps Java readable despite lack of named arguments

## Consequences

CLI:

- command namespaces are designed to be language-projection friendly.

Rust:

- operation granularity must stay stable and explicit.

Python:

- nested modules and dataclasses provide clarity without long positional signatures.

Java:

- API object graph and options builders avoid overload explosion.
