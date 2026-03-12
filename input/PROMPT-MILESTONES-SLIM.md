# Reworked Sysand Prompt With Slim Milestones

You are reworking Sysand from scratch into a new workspace at `/home/erik/dev/sensmetry/reworked-sysand`.

Your job is to finish a coherent CLI design and define how it translates into:

- a canonical Rust library API
- a Python library API
- a Java library API

Use the existing repo at `/home/erik/dev/sensmetry/sysand` only as:

- reference material
- source material
- migration input
- comparison baseline

## Authoritative Documents

You must read and follow these documents first:

- `/home/erik/dev/sensmetry/sysand/rework/cli-binding-rework-strategy.md`
- `/home/erik/dev/sensmetry/sysand/rework/cli-binding-design-rules.md`

Treat them as authoritative.

## Slim Core Mission

Deliver a reviewed, internally consistent design package that answers:

- what the final CLI is
- what the canonical Rust API is
- how that API maps to Python and Java classes/functions/methods

Keep the Rust API as the source of truth, with CLI/Python/Java as projections.

## Out Of Scope (For This Plan)

- JS/WASM API design
- schema/codegen architecture
- generator implementation
- new Rust workspace scaffolding beyond minimal doc structure

## Non-Negotiable Rules

1. Do not preserve old CLI shape by default.
2. Prefer regularity and projection-friendliness over backwards compatibility.
3. Keep operation meaning in command paths, not flags-as-verbs.
4. Make Rust canonical; CLI, Python, and Java must map directly to it.
5. Record important design decisions as ADR-style notes while working.
6. Do not stop at analysis; produce concrete documents.

## Decision Recording Requirement

For every important decision, record:

- the decision
- alternatives considered
- why the chosen option won
- consequences for CLI
- consequences for Rust
- consequences for Python
- consequences for Java

Store these in:

- `docs/decisions/`

## Milestones

### Milestone 1: Frame Scope And Inputs

Tasks:

- read the two authoritative rework documents
- inspect existing CLI/binding shape in the current repo
- create `/home/erik/dev/sensmetry/reworked-sysand` if missing
- create doc skeleton and decision-log location
- write a short slim-scope overview

Exit criteria:

- new workspace and doc skeleton exist
- slim scope is documented
- decision log path exists

### Milestone 2: Conclude Final CLI Spec

Tasks:

- define the full desired CLI tree (namespaces/resources/actions)
- split overloaded command families (including current `info` overloads)
- define command grammar and naming rules
- define operands/options with stable semantics
- define command-level return-shape intent

Constraints:

- must satisfy `cli-binding-design-rules.md`
- every command path must imply one operation shape

Exit criteria:

- a complete CLI spec exists
- unresolved CLI ambiguities are listed explicitly
- key CLI decisions are recorded

### Milestone 3: Define Canonical Rust API

Tasks:

- derive Rust modules/operations directly from finalized CLI
- define input structs and option structs
- define result structs/enums and error model
- define namespace-level conventions (naming, sync/async, fallible patterns)

Constraints:

- Rust model must be cleaner and more explicit than CLI parsing concerns
- CLI must be explainable as thin argument parsing + Rust operation calls

Exit criteria:

- canonical Rust API document exists
- CLI-to-Rust mapping is explicit and complete

### Milestone 4: Translate To Python And Java APIs

Tasks:

- map each Rust operation to Python module/class/function/method shapes
- map each Rust operation to Java package/class/method shapes
- define naming transforms and parameter conventions per language
- define handling of option objects, defaults, and errors per language
- identify and fix mapping awkwardness before finalizing

Constraints:

- avoid language-specific ad hoc operations that do not exist in Rust
- keep each language surface predictable from the same operation model

Exit criteria:

- Python API design doc exists
- Java API design doc exists
- mapping issues are resolved or explicitly called out with rationale

### Milestone 5: Publish Final Cross-Language Mapping Pack

Tasks:

- produce a CLI -> Rust -> Python -> Java mapping matrix
- summarize decisions and unresolved risks
- define recommended next implementation steps after design sign-off

Exit criteria:

- a reviewer can trace any CLI command to Rust, Python, and Java equivalents
- design package is cohesive and ready for implementation planning

## Required Artifacts

At minimum, produce:

- `docs/rework-overview.md`
- `docs/cli/final-cli-spec.md`
- `docs/api/rust-canonical-api.md`
- `docs/api/python-api-shape.md`
- `docs/api/java-api-shape.md`
- `docs/mapping/cli-rust-python-java-matrix.md`
- `docs/decisions/` ADR-style notes

## Final Standard

The result should make it easy for a reviewer to answer:

- what is the final Sysand CLI?
- what Rust operations and types are canonical?
- how does each operation project into Python and Java?
- where are the remaining risks, if any?
