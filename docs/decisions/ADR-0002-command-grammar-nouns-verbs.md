# ADR-0002: Use Noun Paths With Verb Actions

Date: 2026-03-12
Status: Accepted

## Decision

Standardize CLI grammar as noun namespaces ending in explicit verbs.

Examples:

- `project info topic add <VALUE>`
- `project metadata metamodel clear`
- `env source list <IRI>`

## Alternatives Considered

1. Keep flag-as-verb patterns (`--set`, `--add`, `--remove`, `--clear`).
2. Use mixed free-form command naming per feature.
3. Enforce noun-path + verb-action grammar.

## Why Option 3 Won

- It is projection-friendly and predictable.
- It keeps operation meaning in path, not options.
- It allows direct module/method mapping in all bindings.

## Consequences

CLI:

- command tree is deeper but regular.
- mutually exclusive verb flags are removed.

Rust:

- operation modules follow command paths (`project::info::topic::add`).
- less parser-specific conditional logic.

Python:

- natural nested module functions (`sysand.project.info.topic.add`).

Java:

- natural namespace APIs (`client.project().info().topic().add`).
- fewer overloaded methods.
