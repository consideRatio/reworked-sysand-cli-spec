# Sysand CLI and Binding Rework Strategy

## Purpose

This rework is about making Sysand easier to understand, easier to evolve, and
easier to expose consistently across:

- the Rust library
- the Rust CLI
- Python bindings
- Java bindings
- JS/WASM bindings

The main idea is to stop treating these surfaces as separate API design
problems. Instead, Sysand should have one coherent operation model, with
multiple projections.

## Why This Rework Is Worth Doing

The current shape of Sysand has grown command by command, which is normal, but
it creates several problems:

- some CLI commands are overloaded and do multiple conceptual jobs
- some operations are top-level while others are nested inconsistently
- some behaviors are encoded in flags rather than in the command structure
- some commands rely on implicit context in ways that are convenient for humans
  but awkward for libraries
- the existing binding surfaces already show signs of divergence because they
  have to compensate for CLI irregularities

This matters because Sysand is not only a CLI tool. It is also a library-backed
system that needs to work well in:

- automation
- IDE integrations
- build tooling
- browser-hosted flows
- language-specific ecosystems

Without a rework, the likely outcome is:

- more special cases in each binding
- more naming drift between CLI and libraries
- more pressure to hand-maintain wrappers
- more difficulty generating or validating APIs automatically
- more friction when adding new commands

With a rework, the likely outcome is:

- a cleaner CLI grammar
- a clearer Rust API surface
- thinner bindings
- better opportunities for code generation
- more predictable behavior across all surfaces

This is worth doing now because Sysand still appears to be at a stage where the
core structure can be improved before too much compatibility debt accumulates.

## High-Level Strategy

The strategy should be CLI-first in discussion order, but Rust-schema-first in
implementation architecture.

That means:

- define the human-facing command model first, because it is easier to reason
  about and discuss
- constrain that CLI design using rules that ensure it can collapse cleanly into
  a Rust operation model
- make the Rust library the actual source of truth once the model is settled

## Principles First

Start by defining the design principles that all surfaces must obey.

The concrete CLI design rules for this step should live in
[cli-binding-design-rules.md](cli-binding-design-rules.md) and be treated as
the detailed reference for command-shape decisions.

These principles should cover at least:

- Rust library is the primary implementation surface
- CLI is a projection of Rust operations, not an independent behavior model
- Python, Java, and JS/WASM are projections of the same Rust schema
- namespaces are nouns and actions are verbs
- one command shape should imply one operation and one return shape
- required inputs and optional modifiers should be modeled consistently
- side effects and ambient discovery should be explicit
- shared concepts such as resolution options should have shared structured types

This step matters because it gives the later CLI work a standard to optimize
for.

## Design the Desired CLI

After the principles are in place, design the full desired CLI structure.

This is the stage where Sysand should decide things like:

- what the top-level namespaces are
- which resources own which operations
- how overloaded commands such as `info` should be split
- how project-scoped and workspace-scoped operations should differ
- which names should be normalized
- which options should become explicit resources or subcommands

The purpose of this step is to make the command model regular enough that a
user, a maintainer, and a generator can all reason about it the same way.

The important constraint is that CLI design should not be purely taste-driven.
Every CLI decision should be tested against questions like:

- what Rust operation would this map to?
- would Python need invented names to expose this well?
- would Java need awkward overloads or long parameter lists?
- would JS/WASM need brittle positional optional arguments?
- is the operation scope obvious from the command path itself?

## Derive the Canonical Rust Operation Model

Once the desired CLI structure is clear, derive the canonical Rust operation
model from it.

This is where Sysand should define:

- operation namespaces
- operation names
- argument categories
- option structs
- result structs
- error enums
- shared domain types

The Rust operation model should be more stable and more explicit than the CLI.
It is the level that generators and wrappers should consume.

The CLI should then become primarily:

- argument parsing
- validation of CLI-specific input forms
- calls into Rust operations
- formatting of returned structured results

## Validate Across Targets Before Heavy Codegen

Before writing serious generators, validate that the designed operation model
maps naturally into all target surfaces:

- Rust
- CLI
- Python
- Java
- JS/WASM

This step is where hidden design flaws are easiest to catch.

For example:

- a command that looks acceptable in the CLI may produce an awkward Java API
- a convenient negative CLI flag may produce poor Python call ergonomics
- an overloaded command may force conditional return types in several languages

The goal is to normalize the design before generators lock those choices in.

## Define the Schema and Generation Boundary

After the operation model is validated, define the code generation architecture.

The recommended model is:

- annotate Rust operations and shared option/result types
- extract a canonical schema from those annotations
- generate target-specific surfaces from that schema

This should not be one giant proc-macro trying to emit everything directly.
Instead, the clean split is:

- proc-macros and derives to extract Rust structure into metadata
- generators to turn metadata into CLI/binding-specific code

This keeps the target-specific policy where it belongs.

## Build Generators Incrementally

Generators should be developed in stages.

Suggested order:

1. schema output for inspection and tests
2. CLI skeleton generation
3. Python skeleton generation
4. JS/WASM skeleton generation
5. Java skeleton generation
6. richer type mapping, docs, and packaging support

The first goal is not full automation. The first goal is proving that the
schema is sufficient.

## Move Toward Generated Surfaces

Once the schema and generators are reliable, gradually move Sysand toward
generated surfaces where that reduces maintenance burden.

That can include:

- generated command trees
- generated wrapper entrypoints
- generated option/result boilerplate
- generated documentation skeletons

Runtime logic should remain in Rust. What gets generated should mostly be
projection code and repetitive glue.

## Add Governance

Once the new structure is in place, Sysand should add lightweight rules that
keep it coherent over time.

That should include:

- naming conventions
- API review questions for new operations
- compatibility policy for schema changes
- tests for generated outputs
- deprecation strategy across CLI and bindings

Without this, the system will gradually drift back into command-by-command
irregularity.

## Summary

The high-level strategy is:

1. define binding-friendly principles
2. design the desired CLI structure
3. derive the canonical Rust operation model from that CLI
4. validate the mapping across Rust, CLI, Python, Java, and JS/WASM
5. define the schema/codegen architecture
6. build generators incrementally
7. move toward generated surfaces where it makes sense
8. add governance so the design stays coherent

The rework is worth doing because Sysand is no longer just a CLI. It is a
multi-surface toolchain, and the cost of irregularity will only grow as more
operations and integrations are added.
