# Sysand Rework Overview (Slim Milestones)

Date: 2026-03-12
Workspace: `/home/erik/dev/sensmetry/reworked-sysand`

## Slim Scope

This package defines:

- the final CLI shape
- the canonical Rust API as source of truth
- direct Python and Java projections from the Rust model
- a CLI -> Rust -> Python -> Java mapping matrix
- ADR-style decision notes for key design choices

Out of scope for this pass:

- JS/WASM API design
- schema/codegen architecture details
- generator implementation
- non-document workspace scaffolding

## Authoritative Inputs Used

Read and treated as authoritative:

- `/home/erik/dev/sensmetry/sysand/rework/cli-binding-rework-strategy.md`
- `/home/erik/dev/sensmetry/sysand/rework/cli-binding-design-rules.md`

Also inspected for baseline comparison:

- current CLI definitions in `sysand/src/cli.rs`
- command dispatch in `sysand/src/lib.rs`
- current Python binding surface in `bindings/py/src/lib.rs` and `bindings/py/python/sysand/*`
- current Java binding surface in `bindings/java/java/src/main/java/com/sensmetry/sysand/Sysand.java`

## Baseline Findings (Current Repo)

- `info` is overloaded by location (`--path`, `--iri`, `--auto-location`) and by verb-like flags (`--set`, `--add`, `--remove`, `--clear`), which complicates projection.
- Side effects are encoded with negative booleans (`--no-lock`, `--no-sync`, `--no-deps`, `--no-index-symbols`).
- Path options are semantically overloaded (`path` can mean project, env, source, or output depending on command).
- Python and Java APIs already diverge in naming and operation grouping, driven by CLI irregularities.

## Final Design Direction

- Replace flag-as-verb patterns with path-encoded verbs.
- Split local project inspection from remote resolution.
- Use explicit selectors (`--project`, `--workspace`, `--env`) with stable semantics.
- Replace negative side-effect flags with positive enums (`--update`, `--dependency-mode`).
- Make Rust operation types canonical and project CLI/Python/Java from that catalog.

## Produced Artifacts

- `docs/cli/final-cli-spec.md`
- `docs/api/rust-canonical-api.md`
- `docs/api/python-api-shape.md`
- `docs/api/java-api-shape.md`
- `docs/mapping/cli-rust-python-java-matrix.md`
- `docs/decisions/ADR-0001-split-info-and-resolve.md`
- `docs/decisions/ADR-0002-command-grammar-nouns-verbs.md`
- `docs/decisions/ADR-0003-explicit-selectors-and-stable-option-semantics.md`
- `docs/decisions/ADR-0004-update-mode-over-negative-flags.md`
- `docs/decisions/ADR-0005-rust-canonical-operation-model.md`
- `docs/decisions/ADR-0006-python-java-projection-contract.md`

## Milestone Completion Summary

1. Milestone 1 complete: workspace and document skeleton created, slim scope documented, decision log path created.
2. Milestone 2 complete: full CLI tree, grammar rules, option semantics, and command return-shape intent defined.
3. Milestone 3 complete: canonical Rust operation modules, input/option/result types, async conventions, and error model defined.
4. Milestone 4 complete: Python and Java projection docs with naming/parameter/error/default conventions defined.
5. Milestone 5 complete: end-to-end matrix plus unresolved risks and recommended implementation steps provided.
