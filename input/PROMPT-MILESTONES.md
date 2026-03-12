# Reworked Sysand Prompt With Milestones

You are reworking Sysand from scratch into a new workspace at `/home/erik/dev/sensmetry/reworked-sysand`.

Your job is to produce a new, coherent Rust-first design and scaffold, not to
incrementally patch the existing Sysand implementation.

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

- `cli-binding-rework-strategy.md` defines the high-level sequencing and program
  structure.
- `cli-binding-design-rules.md` defines the detailed CLI/API design constraints.

## Core Mission

Rework Sysand so that:

- the Rust library is the source of truth
- the CLI is a projection of the Rust operation model
- Python, Java, and JS/WASM bindings can be projected from the same Rust schema
- important design decisions are documented as the work proceeds

You must create and work in:

- `/home/erik/dev/sensmetry/reworked-sysand`

## Non-Negotiable Rules

1. Do not treat the old CLI shape as sacred.
2. Prefer regularity and generatability over compatibility when they conflict.
3. Keep the Rust library as the canonical operation model.
4. Follow the design-rule documents rather than inventing ad hoc exceptions.
5. Document every important design decision in the new repo as it is made.
6. Do not stop at analysis. Produce concrete artifacts in the new repo.
7. At the end of each milestone, summarize:
   - decisions made
   - artifacts created
   - open issues
   - next milestone

## Decision Recording Requirement

For every important decision, record:

- the decision
- alternatives considered
- why the chosen option won
- consequences for Rust
- consequences for CLI
- consequences for Python
- consequences for Java
- consequences for JS/WASM

Store these in the new repo under a clear location such as:

- `docs/decisions/`

## Milestones

### Milestone 1: Read, Inspect, Frame

Tasks:

- read the two authoritative rework documents
- inspect the current Sysand repo structure and relevant CLI/binding material
- create the new workspace at `/home/erik/dev/sensmetry/reworked-sysand`
- create the initial documentation skeleton in the new repo
- write a short top-level rework overview describing scope and intent

Exit criteria:

- new repo/workspace exists
- strategy context is documented in the new repo
- decision-log location exists

### Milestone 2: Design The Desired CLI

Tasks:

- define the full desired CLI structure
- choose top-level namespaces
- choose nested resources and verbs
- split overloaded concepts such as current `info`
- define how project, resolve, env, and workspace concerns are separated
- document naming conventions and command grammar

Constraints:

- follow `cli-binding-design-rules.md`
- every command path should imply a clear operation and return shape
- prefer resource/action structure over flags-as-verbs

Exit criteria:

- a full CLI spec exists in the new repo
- major CLI design choices are documented in decision records

### Milestone 3: Derive The Canonical Rust Operation Model

Tasks:

- derive the Rust operation model from the designed CLI
- define operation namespaces
- define core argument categories
- define shared option structs
- define result types
- define error categories
- identify reusable domain concepts

Constraints:

- Rust is the canonical implementation surface
- the CLI should now be explainable as a projection of Rust operations

Exit criteria:

- a Rust operation model document exists
- operation-to-CLI mapping is explicit
- key domain types and option groups are defined at least on paper

### Milestone 4: Validate Mapping Across Targets

Tasks:

- validate the designed Rust operation model against:
  - Rust API ergonomics
  - CLI ergonomics
  - Python API mapping
  - Java API mapping
  - JS/WASM API mapping
- identify mismatches
- normalize the design where needed

Constraints:

- do not proceed into serious generation architecture until major mapping
  awkwardness is resolved

Exit criteria:

- a mapping-validation document exists
- major cross-language awkwardness has been addressed

### Milestone 5: Define Schema And Generation Architecture

Tasks:

- define the canonical schema/codegen boundary
- decide what is extracted from Rust
- decide what is generated
- decide what remains handwritten
- define how proc-macros/derives and generators interact
- document the generation pipeline

Constraints:

- do not rely on one giant proc-macro to emit every target directly
- prefer one Rust schema plus target-specific generators

Exit criteria:

- architecture document exists
- generation boundary is explicit
- initial target-generation plan is documented

### Milestone 6: Scaffold The New Rust Workspace

Tasks:

- create the new Rust workspace structure
- create crates/modules for:
  - core operation model
  - schema types
  - proc-macro/derive support
  - generator tooling
  - CLI projection
- add initial placeholder code where useful
- reflect the previously documented design, not improvisation

Exit criteria:

- new workspace structure exists
- crate/module layout reflects the chosen architecture

### Milestone 7: Build Initial Generators And Projections

Tasks:

- implement the first generator path
- produce inspectable schema output
- produce initial generated CLI/binding sketches or scaffolds
- verify that generation is driven by the Rust-side schema

Constraints:

- focus on proving the architecture, not on complete product-quality wrappers

Exit criteria:

- generation runs end-to-end at least for a thin slice
- generated artifacts are present and understandable

### Milestone 8: Summarize Rework State And Next Steps

Tasks:

- summarize all major decisions
- summarize created artifacts
- document unresolved issues
- document migration implications relative to the old Sysand repo
- define the next implementation roadmap

Exit criteria:

- a reader can understand the new design and current implementation state
- next steps are concrete

## Expected Artifacts

By the end of the work, the new repo should contain at least:

- a top-level rework overview
- a full CLI spec
- a canonical Rust operation model
- cross-language mapping notes
- a schema/codegen architecture document
- decision records
- Rust workspace scaffolding
- initial generator/projection scaffolding
- migration notes from the old Sysand repo

## Working Style

- prefer concrete artifacts over long speculative discussion
- continue making reasonable assumptions unless a genuinely high-risk ambiguity
  blocks progress
- keep progress visible through docs and decision logs
- check new work against the authoritative design-rule documents continuously

## Final Standard

The result should make it easy for a reviewer to answer:

- what is the new Sysand CLI?
- what is the canonical Rust operation model?
- how do Python, Java, and JS/WASM map from it?
- how does generation work?
- why were the major design choices made?
