# ADR-0001: Split Project Inspection And External Resolution

Date: 2026-03-12
Status: Accepted

## Decision

Replace overloaded `info` location behavior with two explicit command families:

- local project inspection and mutation under `project ...`
- external lookup under `resolve show ...`

## Alternatives Considered

1. Keep `info` with `--path`, `--iri`, and `--auto-location`.
2. Keep one `info` command but add more strict argument conflict rules.
3. Split by command family (`project` vs `resolve`).

## Why Option 3 Won

- It enforces one command shape per return shape.
- It removes conditional local-vs-remote return semantics from bindings.
- It aligns directly with namespace modeling rules.

## Consequences

CLI:

- `info` overload is removed.
- paths and IRIs are no longer mixed in one command family.

Rust:

- separate operations: `project::show` and `resolve::show`.
- simpler input/result typing.

Python:

- avoids overloaded `info()` return types.
- direct names: `project.show()` and `resolve.show()`.

Java:

- avoids awkward overload sets with divergent return types.
- clean namespaces under `client.project()` and `client.resolve()`.
