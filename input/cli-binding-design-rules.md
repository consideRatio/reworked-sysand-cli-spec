# CLI Design Rules for Binding-Friendly APIs

## Goal

Design the Rust library API and the CLI together so that:

- the Rust library is the primary implementation surface
- the Rust CLI is a thin projection of that library
- Python, Java, and JS/WASM bindings can also be projected from the same Rust
  model without inventing command-specific exceptions

The target outcome is:

- a user who knows the CLI can predict the binding API
- the CLI can be implemented mostly as argument parsing plus calls into Rust API
- bindings do not need ad hoc naming exceptions
- each command has one clear function or method shape
- language-specific wrappers stay thin

This means the design question is not only "is this a good CLI?", but also:

- what Rust function or module path does this command map to?
- can the same Rust operation be exposed naturally in Python, Java, and JS?

## Core Rule

The CLI should express the operation itself in the command path, not in a
combination of flags, implicit context, or output conventions.

Good:

```sh
sysand env install <IRI>
sysand info maintainer add <MAINTAINER>
sysand info maintainer remove <INDEX>
```

Bad:

```sh
sysand env <IRI> --install
sysand info maintainer --add <MAINTAINER>
sysand info maintainer --remove <INDEX>
```

The good form maps directly to bindings:

```python
sysand.env.install("urn:pkg")
sysand.info.maintainer.add("Alice")
sysand.info.maintainer.remove(1)
```

```java
Sysand.env().install("urn:pkg");
Sysand.info().maintainer().add("Alice");
Sysand.info().maintainer().remove(1);
```

```ts
await sysand.env.install("urn:pkg");
await sysand.info.maintainer.add("Alice");
await sysand.info.maintainer.remove(1);
```

## Design Principles

### 0. Start from the Rust library model, not from CLI parsing

The Rust library is the source of truth. The CLI and all foreign-language
bindings should be straightforward adapters over the Rust API.

That implies:

- define resource types and operation types in Rust first
- define structured input objects in Rust first
- define result and error types in Rust first
- design the CLI so each command maps cleanly to one Rust operation

Good architecture:

```text
Rust library API
  -> Rust CLI
  -> Python binding
  -> Java binding
  -> JS/WASM binding
```

Bad architecture:

```text
CLI behavior
  -> inferred Rust implementation
  -> ad hoc wrappers for each language
```

The CLI should not be the place where the true operation model lives.

### 1. Use command path for namespaces, not flags

Every meaningful CLI namespace should become a namespace in bindings.

Rule:

- top-level command maps to top-level function or namespace
- subcommand maps to nested namespace or method
- flags modify behavior, but do not encode the primary action

Good:

```sh
sysand add <IRI>
sysand env install <IRI>
sysand info topic clear
```

Maps to:

```python
sysand.add("urn:pkg")
sysand.env.install("urn:pkg")
sysand.info.topic.clear()
```

Bad:

```sh
sysand info topic --add <TOPIC>
sysand info topic --clear
```

This usually forces awkward binding names like:

```python
sysand.info_add_topic("safety")
sysand.info_clear_topic()
```

### 2. One command shape should imply one return shape

Do not overload a single CLI command so heavily that the binding has to vary
return type based on mutually exclusive options.

Bad:

```sh
sysand info
sysand info --path <PATH>
sysand info --iri <IRI>
sysand info --auto-location <VALUE>
```

This tends to create a binding that returns either one object or a list,
depending on which option was passed.

Prefer:

```sh
sysand project show [--path <PATH>]
sysand resolve show <IRI>
```

Maps cleanly to:

```python
project = sysand.project.show(path=".")
matches = sysand.resolve.show("urn:pkg")
```

If a CLI command can operate on different resource kinds, split it before
designing the bindings.

### 3. Prefer explicit operands over implicit discovery for library-facing behavior

CLI discovery can be convenient for humans, but it becomes surprising in
libraries.

Good CLI design for bindings:

- allow explicit path/config/env operands everywhere important
- keep discovery as a CLI convenience, not the only behavior

Example:

```sh
sysand sync --project <PATH> --config <FILE>
```

instead of relying only on:

- current working directory
- auto-discovered `sysand.toml`
- implicitly chosen environment

Bindings can still offer defaults, but they should not need hidden global state
to function.

### 4. Keep operand meaning stable across the command family

The same option name should mean the same thing everywhere.

Bad:

- `--path` means project path in one command
- `--path` means source archive in another
- `--path` means environment location somewhere else

Prefer dedicated names:

- `--project`
- `--source-path`
- `--env-path`
- `--config`
- `--target`

This matters more in bindings than in CLI help text, because each distinct
meaning usually becomes a different parameter name.

### 5. Represent actions as verbs and resources as nouns

A binding-friendly CLI has a consistent grammar:

- nouns for namespaces/resources
- verbs for actions

Good:

```sh
sysand env create
sysand env install <IRI>
sysand info maintainer add <NAME>
sysand info maintainer list
```

Less good:

```sh
sysand env
sysand info maintainer --add <NAME>
```

The explicit verb gives Java and WASM especially useful structure because they
do not have Python-style keyword-only ergonomics to compensate for ambiguity.

### 6. Avoid command-specific boolean inversions when possible

Flags like `--no-lock`, `--no-sync`, `--no-index-symbols` are sometimes fine,
but they make binding APIs harder to read because the parameter becomes a
negative boolean.

Prefer one of these, in order:

1. a positive mode enum
2. a positive flag
3. a negative flag only if the CLI default is deeply established

Example:

```sh
sysand add <IRI> --update manifest
sysand add <IRI> --update lock
sysand add <IRI> --update sync
```

This maps better than:

```python
sysand.add("urn:pkg", update="manifest")
```

compared with:

```python
sysand.add("urn:pkg", no_lock=True, no_sync=True)
```

The enum form is easier to document and scales better when behavior expands.

### 7. Use arguments for required data, options for modifiers

A simple mapping rule works well across languages:

- required CLI positional arguments become required function parameters
- optional CLI flags become optional named properties/parameters

Example:

```sh
sysand clone <LOCATOR> --target <PATH> --version <VERSION> --no-deps
```

Maps naturally to:

```python
sysand.clone(locator, *, target=".", version=None, no_deps=False)
```

```java
Sysand.clone(locator, new CloneOptions().target(target).version(version).noDeps(true));
```

```ts
await sysand.clone(locator, { target, version, noDeps: true });
```

Do not make essential command inputs optional flags unless there is a strong
reason.

### 8. Prefer explicit subcommands over mode flags

When two modes do substantially different work, use two commands.

Prefer:

```sh
sysand build project
sysand build workspace
```

instead of:

```sh
sysand build --workspace
```

This avoids overloaded bindings such as `build(workspace=True)` and makes return
types clearer.

### 9. Design for structured output first

Bindings should return structured values, not parsed CLI text.

That means the CLI should be designed around a real operation model:

- identify the resource being acted on
- identify the mutation or query
- define the structured result
- then decide how the CLI prints it

If the only CLI contract is human-readable stdout, bindings will inherit a poor
model.

### 10. Make side effects explicit

Commands that mutate one file and also update other system state are convenient
for CLI users but expensive for bindings.

Example:

```sh
sysand add <IRI>
```

If that also edits config, regenerates a lockfile, and syncs an environment,
the binding must either:

- preserve that coupling forever, or
- introduce exceptions and extra controls

Prefer to expose side effects explicitly:

```sh
sysand add <IRI> --update sync
```

or split operations:

```sh
sysand add <IRI>
sysand lock
sysand sync
```

The important point is that the side-effect model must be obvious.

## Rust Library Guidelines

Because Rust is the implementation layer, the design should work there first.

Recommended Rust shape:

- required inputs as ordinary function parameters
- optional modifiers grouped into typed option structs
- structured results as named structs/enums
- failures as typed error enums
- modules reflect command namespaces where that helps discoverability

Good Rust shape:

```rust
pub fn clone(locator: &str, options: CloneOptions) -> Result<ProjectPath, SysandError>;

pub fn add(iri: &str, version: Option<&str>, options: AddOptions)
    -> Result<AddResult, SysandError>;
```

Avoid:

```rust
pub fn clone(
    locator: &str,
    target: Option<&Path>,
    version: Option<&str>,
    no_deps: bool,
    include_std: bool,
    no_index: bool,
    index: Vec<String>,
) -> Result<(), String>;
```

Rust-specific guidance:

- prefer option structs over long parameter lists
- prefer enums over paired booleans for mutually exclusive modes
- prefer dedicated types for repeated concepts like resolution, source, and
  update mode
- return typed result structs when an operation does more than "succeed/fail"
- keep CLI-only concerns out of core operations: color, prompting, terminal
  formatting, and cwd-based policy should stay at the CLI layer

Example:

```rust
pub struct ResolveOptions {
    pub index: Vec<Url>,
    pub default_index: Vec<Url>,
    pub no_index: bool,
    pub include_std: bool,
}

pub enum UpdateMode {
    Manifest,
    Lock,
    Sync,
}
```

If the Rust function signature is already awkward, every other binding will be
awkward too.

## Language Mapping Guidelines

### Python

Python supports both positional and named arguments, so it is the easiest target
for a CLI-to-library mapping.

Recommended mapping:

- required operands become positional parameters
- modifiers become keyword-only parameters
- repeated option groups become typed option objects if shared across commands

Good Python shape:

```python
sysand.clone(locator, *, target=".", version=None, resolve=ResolveOptions())
sysand.add(iri, version=None, *, project=".", source=None, update="sync")
```

Avoid:

```python
sysand.clone(locator, target, version, no_deps, include_std)
```

That form is too easy to misuse and does not scale when options grow.

Python-specific guidance:

- use positional parameters sparingly, mostly for one or two required operands
- make all optional behavior keyword-only using `*`
- prefer `None` for omitted optional values
- prefer enums/objects over clusters of related booleans
- follow the Rust model closely, but translate option structs into keyword-only
  parameters or explicit helper objects where it improves readability

### Java

Java has no named arguments, so large parameter lists become unreadable quickly.

Recommended mapping:

- required operands stay as normal parameters
- optional settings go in an options object or builder
- return typed classes, not maps

Good Java shape:

```java
Sysand.clone(locator, new CloneOptions()
    .setTarget(target)
    .setVersion(version)
    .setResolve(resolveOptions));
```

Avoid:

```java
Sysand.clone(locator, target, version, noDeps, includeStd, noIndex, indexes);
```

CLI implication:

- avoid commands with many unrelated optional flags
- group frequently repeated options into coherent sets
- keep the number of required operands small

Java should usually mirror Rust option structs as Java classes/builders rather
than flattening them.

If the CLI uses a large set of shared resolution flags, that strongly suggests a
single `ResolveOptions` type in bindings.

### WASM / JavaScript

The WASM-facing API will usually be consumed from JavaScript or TypeScript, so
the natural mapping is:

- required operands as leading parameters
- optional settings as a single options object
- async operations as promises

Good JS/TS shape:

```ts
await sysand.clone(locator, {
  target,
  version,
  resolve: { index: [url], includeStd: true },
});
```

Avoid APIs with many positional optional parameters, because they are brittle in
JS and harder to type well in TS.

CLI implication:

- favor named modifiers over positional optional operands
- avoid output modes that depend on terminal behavior
- prefer explicit command distinctions over polymorphic behavior
- mirror Rust option structs as JS objects rather than flattening everything

## Practical Mapping Rules

These rules can be applied mechanically during CLI review.

The ideal mapping chain is:

```text
CLI command -> Rust operation -> Python/Java/JS binding
```

not:

```text
CLI command -> custom per-language wrapper logic
```

### Commands

- `tool foo` maps to `foo()`
- `tool foo bar` maps to `foo.bar()`
- `tool foo bar baz` maps to `foo.bar.baz()`

and should usually also map to a Rust module or operation namespace such as:

- `crate::foo::run`
- `crate::foo::bar`
- `crate::foo::bar::execute`

If that mapping feels awkward, the CLI shape is probably awkward too.

### Arguments

- required positional CLI arguments map to required parameters
- variadic positional CLI arguments map to arrays/lists
- optional flags map to optional fields/keyword args

Example:

```sh
sysand include [PATHS]...
```

Maps to:

```python
sysand.include(paths, *, compute_checksum=False)
```

```java
Sysand.include(paths, new IncludeOptions().setComputeChecksum(true));
```

```ts
await sysand.include(paths, { computeChecksum: true });
```

### Booleans

- `--flag` maps to `flag=True`
- `--no-flag` maps to `flag=False` only if the language API chooses the positive name

Example:

```sh
sysand include --no-index-symbols
```

Better binding:

```python
sysand.include(paths, *, index_symbols=False)
```

Do not mirror the negative name into the binding unless compatibility forces it.

### Repeated flags

- repeated CLI options usually map to lists

Example:

```sh
sysand resolve show <IRI> --index A --index B
```

Maps to:

```python
sysand.resolve.show(iri, *, resolve=ResolveOptions(index=["A", "B"]))
```

### Mutually exclusive options

If the CLI allows mutually exclusive modes, bindings should not have to accept
an invalid state.

Bad CLI:

```sh
sysand info metamodel --set sysml --set-custom <URI>
```

Better CLI:

```sh
sysand info metamodel set-standard sysml --release 20250201
sysand info metamodel set-custom <URI>
sysand info metamodel clear
```

This removes invalid combinations before they reach the binding API.

## Anti-Patterns

### One command, many resource kinds

Bad:

```sh
sysand info --path <PATH>
sysand info --iri <IRI>
sysand info --auto-location <VALUE>
```

Why it is bad:

- binding return types become conditional
- documentation has to describe precedence rules
- Java overloads become messy

### Flags as verbs

Bad:

```sh
sysand info topic --add X --remove 2 --clear
```

Why it is bad:

- the binding needs separate invented function names
- mutually exclusive flag validation moves into every wrapper

### Hidden ambient context

Bad:

- current directory selects project
- config file is auto-discovered
- environment path is implied
- remote resolution depends on global process state

Why it is bad:

- hard to test
- hard to embed
- surprising in IDEs and browser-hosted runtimes

### Text-oriented output contract

Bad:

- numbered output
- human formatting as the main API contract
- different output depending on TTY

Why it is bad:

- bindings have to bypass the CLI entirely
- output becomes impossible to stabilize

## Recommended Checklist

Before adding or changing a CLI command, ask:

1. What Rust function, module, or operation type should this map to?
2. Can the CLI implementation mostly parse arguments and call that Rust operation?
3. Does the command have exactly one resource kind and one return shape?
4. Are required inputs positional and modifiers optional?
5. Are we using flags to modify behavior rather than encode the main action?
6. Can Python expose this with one or two positional parameters and keyword-only options?
7. Can Java expose this without a long boolean-heavy parameter list?
8. Can WASM/JS expose this as `(requiredArgs..., options)`?
9. Are side effects explicit?
10. Can the command run correctly with explicit paths/config instead of ambient discovery?
11. If we had to generate the CLI and all bindings mechanically from the Rust operation schema, would the result be acceptable?

If the answer to the last question is no, the CLI likely needs to change.

## Summary

The simplest way to get good bindings is to make the Rust API and CLI more
regular:

- a clear Rust operation model first
- namespaces in the command path
- verbs as subcommands
- required data as arguments
- modifiers as options
- one command shape, one return shape
- explicit resources and side effects

When the Rust API and CLI follow those rules, the Rust CLI can stay thin and
Python, Java, and WASM bindings can all use idiomatic APIs without diverging
from each other.
