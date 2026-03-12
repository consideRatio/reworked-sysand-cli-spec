# Sysand Binding API Alignment Proposal

## Goal

If you know the CLI, you know the binding. Each CLI command maps to one binding
function with the same name and idiomatic casing per language.

## Design Principles

1. **CLI command = binding function**: `sysand add` → `sysand.add()`
2. **CLI subcommand = namespaced**: `sysand env install` → `sysand.env.install()`
3. **CLI flags = keyword/optional params**: `--no-deps` → `no_deps=True`
4. **Same names across languages** (with idiomatic casing)
5. **Resolution options as a shared config object** (not repeated per function)
6. **Return structured types**; never print to stdout
7. **Exclude CLI-only behaviors**: no interactive prompts, no colored output, no
   implicit config file discovery (pass config explicitly)

---

## Proposed Python API

```python
import sysand

# ──────────────────────── Project lifecycle ────────────────────────

sysand.init(path=".", *, name=None, version="0.0.1", license=None,
            no_semver=False, no_spdx=False)

sysand.clone(locator, *, target=".", version=None, resolve_opts=None,
             no_deps=False)

sysand.build_project(path=".", *, output=None) -> Path
    # Builds a single project .kpar archive. Returns path to built file.

sysand.build_workspace(path=".", *, output=None) -> list[Path]
    # Builds all projects in a workspace. Returns paths to all built .kpar files.

# ──────────────────────── Dependency management ────────────────────

sysand.add(iri, version=None, *, path=".", source=None,
           resolve_opts=None, no_lock=False, no_sync=False)
    # By default, add() ALSO runs lock + sync (matching CLI behavior).
    # Pass no_lock=True, no_sync=True to only update the manifest.
    # source: accepts a Source object, or a plain string for auto-detection
    # sysand.add("urn:pkg", source="./local")         # auto-detect
    # sysand.add("urn:pkg", source=Source.as_editable("./local"))  # explicit

sysand.remove(iri, *, path=".")

# ──────────────────────── Source management ─────────────────────────

sysand.include(paths, *, path=".", compute_checksum=False,
               index_symbols=True, force_format=None)
    # Processes files sequentially; not atomic (partial include possible on error)

sysand.exclude(paths, *, path=".")

# ──────────────────────── Resolution & sync ─────────────────────────

sysand.lock(*, path=".", resolve_opts=None)

sysand.sync(*, path=".", resolve_opts=None)

# ──────────────────────── Project info (read) ───────────────────────

@overload
sysand.info(*, path=".") -> InterchangeProject: ...
@overload
sysand.info(*, iri: str, resolve_opts=None) -> list[InterchangeProject]: ...

sysand.info(*, path=".", iri=None, resolve_opts=None)
    # Without iri: local project info, returns InterchangeProject
    # With iri=: remote lookup, returns list[InterchangeProject]
    # Mirrors CLI: `sysand info` (local) vs `sysand info --iri X` (remote)
    # @overload declarations in .pyi stubs ensure type checkers can narrow
    # the return type based on which keyword args are passed.

# ──────────────────────── Project info (write) ──────────────────────
# Typed functions matching CLI subcommands with field-specific flags.
# These are top-level functions, NOT methods on a namespace object.

sysand.info_set_name(name, *, path=".")
sysand.info_set_description(description, *, path=".")  # None to clear
sysand.info_set_version(version, *, path=".", no_semver=False)
sysand.info_set_license(license, *, path=".", no_spdx=False)  # None to clear
sysand.info_set_website(website, *, path=".")  # None to clear
sysand.info_set_metamodel(*, path=".", kind=None, release=None,
                          custom=None)  # None to clear
sysand.info_set_includes_derived(value, *, path=".")  # None to clear
sysand.info_set_includes_implied(value, *, path=".")  # None to clear

# List-valued fields: add/remove instead of full replace
sysand.info_add_maintainer(maintainer, *, path=".")
sysand.info_remove_maintainer(index, *, path=".")
sysand.info_set_maintainers(maintainers, *, path=".")  # full replace

sysand.info_add_topic(topic, *, path=".")
sysand.info_remove_topic(index, *, path=".")
sysand.info_set_topics(topics, *, path=".")  # full replace

# ──────────────────────── Sources listing ───────────────────────────

sysand.sources(*, path=".", no_deps=False, include_std=False) -> list[Path]

# ──────────────────────── Environment ───────────────────────────────

sysand.env.create(path=DEFAULT_ENV_NAME)

sysand.env.install(iri, version=None, *, env_path=DEFAULT_ENV_NAME,
                   source=None, resolve_opts=None,
                   allow_overwrite=False, allow_multiple=False,
                   no_deps=False)

sysand.env.uninstall(iri, version=None, *, env_path=DEFAULT_ENV_NAME)

sysand.env.list(*, env_path=DEFAULT_ENV_NAME) -> list[InterchangeProject]

sysand.env.sources(iri, version=None, *, env_path=DEFAULT_ENV_NAME,
                   no_deps=False, include_std=False) -> list[Path]

# ──────────────────────── Utility ───────────────────────────────────

sysand.project_root(*, path=".") -> Path
    # Returns Path (not print). Renamed from CLI's `print-root`.

sysand._run_cli(args: list[str]) -> bool
    # Escape hatch: runs full CLI. Underscore prefix signals this is not
    # part of the stable public API — use for features not yet exposed
    # as binding functions.
```

### Shared Types

```python
@dataclass
class ResolveOptions:
    """Mirrors CLI's --index, --default-index, --no-index, --include-std."""
    index: list[str] | None = None           # matches CLI flag name
    default_index: list[str] | None = None   # matches CLI flag name
    no_index: bool = False
    include_std: bool = False

@dataclass
class Source:
    """Specifies where a dependency comes from.
    Factory methods mirror CLI's --as-* and --from-* flags.
    A plain string can also be passed to add() for auto-detection."""
    @classmethod
    def as_editable(cls, path: str | Path) -> Source: ...
    @classmethod
    def as_local_src(cls, path: str | Path) -> Source: ...
    @classmethod
    def as_local_kpar(cls, path: str | Path) -> Source: ...
    @classmethod
    def as_remote_src(cls, url: str) -> Source: ...
    @classmethod
    def as_remote_kpar(cls, url: str) -> Source: ...
    @classmethod
    def as_remote_git(cls, url: str) -> Source: ...
    @classmethod
    def from_path(cls, path: str | Path) -> Source: ...  # auto-detect
    @classmethod
    def from_url(cls, url: str) -> Source: ...            # auto-detect

# Return type used across all bindings (same name in every language)
@dataclass
class InterchangeProject:
    info: InterchangeProjectInfo
    metadata: InterchangeProjectMetadata

@dataclass
class InterchangeProjectInfo:
    name: str
    description: str | None
    version: str
    license: str | None
    maintainer: list[str]
    website: str | None
    topic: list[str]
    usage: list[InterchangeProjectUsage]

@dataclass
class InterchangeProjectUsage:
    resource: str
    version_constraint: str | None

@dataclass
class InterchangeProjectMetadata:
    index: dict[str, str]
    created: datetime
    metamodel: str | None
    includes_derived: bool | None
    includes_implied: bool | None
    checksum: list[InterchangeProjectChecksum] | None

@dataclass
class InterchangeProjectChecksum:
    value: str
    algorithm: str
```

During the TypedDict → dataclass transition, dataclasses implement
`collections.abc.Mapping` so that `project["name"]`, `**project`,
`dict(project)` continue to work, emitting `FutureWarning` (visible by
default, unlike `DeprecationWarning`).

All dataclasses also provide a `to_dict()` method (uses `dataclasses.asdict()`
internally) as the recommended serialization path.

**Validated migration caveats** (from proof-of-concept):

- `json.dumps(project)` **fails** — use `json.dumps(project.to_dict())` instead
- `isinstance(project, dict)` **returns `False`** — use `isinstance(project, Mapping)`
- All other dict-like operations work via `Mapping` protocol with `FutureWarning`

### Error Types

```python
class SysandError(Exception):
    """Base exception for all sysand errors."""

class ProjectNotFoundError(SysandError):
    """Project not found at path or IRI not resolvable."""
    path: str | None = None
    iri: str | None = None

class ProjectAlreadyExistsError(SysandError):
    """Project or env already exists at the given path."""
    path: str

class SourceNotFoundError(SysandError):
    """Source file not found in project metadata (for exclude)."""
    source_path: str

class ValidationError(SysandError):
    """Base for all validation errors."""
class SemverValidationError(ValidationError):
    """Invalid semantic version string."""
    version: str
class SpdxValidationError(ValidationError):
    """Invalid SPDX license expression."""
    license: str
class ChecksumValidationError(ValidationError):
    """Checksum mismatch during sync."""
    iri: str
class IncompleteProjectError(ValidationError):
    """Project missing required info or metadata."""
    missing: str   # "info" or "metadata"

class ResolutionError(SysandError):
    """Dependency resolution failure."""
    iri: str | None = None
    index_urls: list[str] | None = None

class SyncError(SysandError):
    """Error during environment synchronization."""
    iri: str | None = None
    source_type: str | None = None  # "remote_src", "remote_kpar", etc.

class SysandIOError(SysandError): ...
class SerializationError(SysandError): ...
class SymbolExtractionError(SysandError):
    """Failed to extract symbols from a source file (during include)."""
    source_path: str
```

All exceptions carry structured context fields (not just message strings)
so users can programmatically inspect failures. Mapping from Rust error
variants:

| Rust Error                          | Python Exception                |
| ----------------------------------- | ------------------------------- |
| `InitError::SemVerParse`            | `SemverValidationError`         |
| `InitError::SPDXLicenseParse`       | `SpdxValidationError`           |
| `InitError::Project(AlreadyExists)` | `ProjectAlreadyExistsError`     |
| `AddError::MissingInfo`             | `IncompleteProjectError`        |
| `RemoveError::UsageNotFound`        | `ProjectNotFoundError(iri=...)` |
| `IncludeError::Extract`             | `SymbolExtractionError`         |
| `IncludeError::UnknownFormat`       | `ValidationError`               |
| `ExcludeError::SourceNotFound`      | `SourceNotFoundError`           |
| `InfoError::NoResolve`              | `ProjectNotFoundError(iri=...)` |
| `LockError::Solver`                 | `ResolutionError`               |
| `SyncError::BadChecksum`            | `ChecksumValidationError`       |
| `SyncError::Missing*Storage`        | `SyncError(source_type=...)`    |
| `*::Io`                             | `SysandIOError`                 |
| `*::Serialize`                      | `SerializationError`            |

Note: current Python binding maps most errors to blanket `PyRuntimeError`.
This hierarchy requires rewriting the error mapping in `bindings/py/src/lib.rs`
for every exposed function.

### Session Object (recommended for shared config)

```python
# Instead of passing resolve_opts= and path= to every call, use a Session
# (follows boto3 pattern — thread-safe, no module-level state):
session = sysand.Session(
    path="./mylib",                                  # default project path
    index=["https://my-registry.com"],
    include_std=True,
)
session.add("urn:my:package", "^1.0")
session.lock()
session.sync()

# Session duplicates the top-level API. Each method passes the session's
# path and ResolveOptions through to the underlying Rust calls.
# Top-level functions (sysand.add, sysand.lock, etc.) always use defaults.
# Per-call overrides are still possible: session.add(..., path="./other")
```

---

## Proposed Java API

The current POM targets Java 8 (`maven.compiler.source=1.8`). This means no
records, sealed classes, or Panama FFI. The API uses builders and checked
exceptions accordingly. Consider raising to Java 17+ in a future major version.

**JNI codegen**: JNI requires hand-writing mangled function names like
`Java_com_sensmetry_sysand_Sysand_00024Env_create` (where `_00024` encodes `$`
for inner classes). A `#[jni_export]` proc-macro in `sysand-macros` eliminates
this by generating the correct mangled name from a Java-style dotted path:

```rust
// In sysand-macros — generates the #[unsafe(no_mangle)] pub extern "system" fn
// with the correct JNI name: Java_com_sensmetry_sysand_Sysand_00024Env_create
#[jni_export("com.sensmetry.sysand.Sysand.Env", "create")]
fn env_create(mut env: JNIEnv<'local>, _class: JClass<'local>, path: JString<'local>) {
    // ...
}
```

This makes inner classes (`Sysand.Env`, `Sysand.Info`) cost-free on the Rust side,
since developers never write or read the mangled names. PyO3 and wasm-bindgen
already provide equivalent codegen for Python and JS respectively — this macro
brings JNI to parity.

**Shared tokio runtime**: All JNI calls should share a single `tokio::runtime::Runtime`
via `OnceLock`, rather than creating one per call (current approach). The shared
reqwest client should also be reused for connection pooling.

```java
package com.sensmetry.sysand;

// Inner classes for namespacing (Sysand.Env, Sysand.Info).
// JNI name mangling (_00024 for $) is handled by the #[jni_export] proc-macro
// so Rust developers never write or read mangled names.

public class Sysand {
    // ── Project lifecycle ──
    static void init(Path path, InitOptions opts) throws SysandException;
    static void clone(String locator, CloneOptions opts) throws SysandException;
    static void buildProject(Path path) throws SysandException;
    static void buildProject(Path path, Path output) throws SysandException;
    static void buildWorkspace(Path path) throws SysandException;
    static void buildWorkspace(Path path, Path output) throws SysandException;
        // Keep explicit project/workspace — auto-detection is wrong for
        // library API where explicitness is valued (Maven plugin uses this).

    // ── Dependency management ──
    static void add(String iri, Path path) throws SysandException;
    static void add(String iri, String version, Path path) throws SysandException;
    static void add(String iri, String version, Path path,
                    AddOptions opts) throws SysandException;
    static void remove(String iri, Path path) throws SysandException;

    // ── Source management ──
    static void include(List<Path> paths, Path path,
                        boolean computeChecksum, boolean indexSymbols,
                        String forceFormat) throws SysandException;
    static void exclude(List<Path> paths, Path path) throws SysandException;

    // ── Resolution & sync ──
    static void lock(Path path, ResolveOptions opts) throws SysandException;
    static void sync(Path path, ResolveOptions opts) throws SysandException;

    // ── Project info (read) ──
    static InterchangeProject info(Path path) throws SysandException;
    static InterchangeProject[] info(URI uri,
                                     ResolveOptions opts) throws SysandException;

    // ── Sources ──
    static List<Path> sources(Path path, boolean noDeps,
                              boolean includeStd) throws SysandException;

    // ── Utility ──
    static Path projectRoot(Path path) throws SysandException;
    static String defaultEnvName();

    // ── Environment operations (inner class) ──
    public static class Env {
        static void create(Path path) throws SysandException;
        static void install(String iri,
                            EnvInstallOptions opts) throws SysandException;
        static void uninstall(String iri, String version,
                              Path envPath) throws SysandException;
        static List<InterchangeProject> list(Path envPath) throws SysandException;
        static List<Path> sources(String iri,
                                  EnvSourcesOptions opts) throws SysandException;
    }

    // ── Info mutations (inner class) ──
    public static class Info {
        static void setName(String name, Path path) throws SysandException;
        static void setVersion(String version, Path path,
                               boolean noSemver) throws SysandException;
        static void setLicense(String license, Path path,
                               boolean noSpdx) throws SysandException;
        static void setDescription(String description,
                                   Path path) throws SysandException;
        static void setWebsite(String website, Path path) throws SysandException;
        static void setMetamodel(MetamodelOptions opts,
                                 Path path) throws SysandException;
        static void addMaintainer(String maintainer,
                                  Path path) throws SysandException;
        static void removeMaintainer(int index,
                                     Path path) throws SysandException;
        static void addTopic(String topic, Path path) throws SysandException;
        static void removeTopic(int index, Path path) throws SysandException;
    }
}

// ── Options (builder pattern for classes with 4+ fields) ──
public class ResolveOptions {
    // Fields: index, defaultIndex, noIndex, includeStd
    public static Builder builder() { ... }
}

public class AddOptions {
    // Fields: source, resolveOptions, noLock, noSync
    public static Builder builder() { ... }
}

public class EnvInstallOptions {
    // Fields: envPath, version, source, resolveOptions,
    //         allowOverwrite, allowMultiple, noDeps
    public static Builder builder() { ... }
}

// Small option groups (include, sources) use flat parameters instead.
```

### Java Exceptions

```java
// Idiomatic Java: *Exception suffix (not *Error, which implies java.lang.Error)
// All checked exceptions — enterprise consumers expect compiler-enforced handling.
com.sensmetry.sysand.exceptions.SysandException                  // base (checked)
com.sensmetry.sysand.exceptions.ProjectNotFoundException
com.sensmetry.sysand.exceptions.ProjectAlreadyExistsException
com.sensmetry.sysand.exceptions.SourceNotFoundException
com.sensmetry.sysand.exceptions.IncompleteProjectException
com.sensmetry.sysand.exceptions.ValidationException              // base for validation
com.sensmetry.sysand.exceptions.InvalidSemanticVersionException  // kept (not collapsed)
com.sensmetry.sysand.exceptions.InvalidSPDXLicenseException      // kept (not collapsed)
com.sensmetry.sysand.exceptions.ChecksumValidationException
com.sensmetry.sysand.exceptions.ResolutionException
com.sensmetry.sysand.exceptions.SyncException
com.sensmetry.sysand.exceptions.SysandIOException               // not IOError (conflicts with java.io.IOError)
com.sensmetry.sysand.exceptions.SerializationException
com.sensmetry.sysand.exceptions.SymbolExtractionException
```

---

## Proposed JS/WASM API

```typescript
import { Sysand, ResolveOptions } from "sysand";

// Browser: localStorage backend
const sysand = new Sysand({ prefix: "myapp" });

// ── Project lifecycle ──
await sysand.init(options?: { path?, name?, version?, license? });
await sysand.buildProject(options?: { path?, output? });
// buildWorkspace not available in browser — no filesystem

// ── Dependency management ──
await sysand.add(iri: string, options?: { version?, path?, source?, resolveOpts?, noLock?, noSync? });
await sysand.remove(iri: string, options?: { path? });

// ── Source management ──
await sysand.include(paths: string[], options?: { path?, computeChecksum?, indexSymbols?, forceFormat? });
await sysand.exclude(paths: string[], options?: { path? });

// ── Project info ──
await sysand.info(options?: { path? }): InterchangeProject;

// ── Environment ──
await sysand.env.create(path?: string);
await sysand.env.install(iri: string, options?: { version?, source?, resolveOpts? });
await sysand.env.uninstall(iri: string, version?: string);
await sysand.env.list(): InterchangeProject[];
await sysand.env.sources(iri: string, options?: { version?, noDeps?, includeStd? }): string[];

// ── Sources ──
await sysand.sources(options?: { path?, noDeps?, includeStd? }): string[];

// All operations are async (WASM + localStorage are synchronous but
// future Node.js filesystem/network backends will need async).
```

Note: `clone`, `lock`, `sync`, `info(iri=...)`, `buildWorkspace` omitted from JS
initially — they require networking or filesystem capabilities that the browser
localStorage backend cannot support. Add when Node.js backend lands.

---

## Current → Proposed: Breaking Changes

### Python

| Current                     | Proposed                         | Reason                                                                 |
| --------------------------- | -------------------------------- | ---------------------------------------------------------------------- |
| `new(name, version, path)`  | Removed                          | Use `init()`                                                           |
| `init(name, version, path)` | `init(path, *, name, version)`   | Path-first; all params keyword-only to prevent silent positional swaps |
| `add(path, iri, version)`   | `add(iri, version, *, path)`     | IRI-first; `path` keyword-only                                         |
| `info_path(path)`           | `info(path=path)`                | Consistent naming                                                      |
| `info(uri, ...)`            | `info(iri=uri, ...)`             | Single function, `iri` kwarg triggers remote                           |
| `env.env(path)`             | `env.create(path)`               | Clearer intent                                                         |
| `env.install_path(...)`     | `env.install(...)`               | Simpler name                                                           |
| `TypedDict` models          | `@dataclass` models              | Better ergonomics; `Mapping` protocol during transition                |
| `tuple[Info, Meta]` returns | `InterchangeProject` dataclass   | Named access; consistent name across all bindings                      |
| stdlib exceptions           | `SysandError` hierarchy          | Catchable, consistent, structured fields                               |
| `build(output, path)`       | `build_project(path, *, output)` | Explicit project/workspace; path-first                                 |
| `include_deps=True`         | `no_deps=False`                  | Match CLI flag name (Principle 3)                                      |

**Deprecation strategy** (pre-1.0):

- Old names kept as aliases for **1 minor release**
- TypedDict → dataclass: use `FutureWarning` (visible by default), implement
  `collections.abc.Mapping` on dataclasses during transition
- Simple renames: use `DeprecationWarning`
- Post-1.0: switch to 2-release / 6-month policy

**`path` is keyword-only in all functions** to prevent silent breakage when
parameter order changes (e.g., current `add(path, iri)` → new `add(iri, *, path)`).

**Two-phase migration for positional arg changes**: Since aliases cannot fix
argument _order_ changes, the safe path is:

1. Release N: make `path` keyword-only in old API (deprecate positional `path`)
2. Release N+1: rename/reorder functions per this proposal

**`new()` removal note**: Old `new()` created the target directory if missing;
`init()` does not. Users must `os.makedirs(path, exist_ok=True)` before
`init()`, or we add a `mkdir=True` parameter to `init()`.

### Java

| Current                              | Proposed                  | Reason                                               |
| ------------------------------------ | ------------------------- | ---------------------------------------------------- |
| `Sysand.env(path)`                   | `Sysand.Env.create(path)` | Inner class, clearer intent                          |
| `Sysand.infoPath(path)`              | `Sysand.info(path)`       | Overload, not rename                                 |
| `Sysand.buildProject/buildWorkspace` | Kept as-is                | Explicit > auto-detect for library API               |
| `*Error` exception names             | `*Exception` names        | Java convention (`*Error` implies `java.lang.Error`) |
| Missing operations                   | Added                     | Feature parity                                       |
| Maven plugin: `Sysand.infoPath()`    | `Sysand.info()`           | Plugin must be updated in same release               |

### JS

| Current                        | Proposed              | Reason                         |
| ------------------------------ | --------------------- | ------------------------------ |
| `do_new_js_local_storage(...)` | `sysand.init(...)`    | User-facing name               |
| `do_env_js_local_storage(...)` | `sysand.env.create()` | Consistent naming              |
| Free functions                 | Instance methods      | Prefix config on constructor   |
| `Project` type name            | `InterchangeProject`  | Consistent across all bindings |

---

## Implementation Phases

### Phase 0: Core library changes (unblocks all bindings)

- `LocalSrcProject::open()` convenience constructor
- Info mutation commands (`do_set_name`, `do_set_version`, etc.)
- `ResolverBuilder` to eliminate resolver boilerplate
- `do_sources_env` orchestration function
- `do_sync_local` filesystem facade
- `do_clone` orchestration function
- All changes are additive — no existing API breaks

### Phase 1: Python alignment (most users, most complete)

- Restructure to match CLI command names
- Wire up new core functions: `clone`, `lock`, `sync`, `env.uninstall`, `env.list`, all `info` mutations
- Add `ResolveOptions`, `Source`, `Session`, error hierarchy with structured fields
- Replace TypedDicts with dataclasses (implement `Mapping` protocol for transition)
- Ensure all I/O-bound Rust functions use `py.detach()` to release the GIL
- Generate `.pyi` type stubs for the `_sysand_core` module
- Make `path` keyword-only in all functions
- Deprecation aliases for old API
- Test parity with CLI for each operation

### Phase 2: Java expansion

- Add inner classes `Sysand.Env`, `Sysand.Info`
- Add: add/remove, include/exclude, lock/sync, env operations, sources
- Builder-pattern options classes (only for 4+ field groups)
- Rename exceptions to `*Exception` convention; keep fine-grained subtypes
- Share single tokio runtime + reqwest client via `OnceLock`
- Update Maven plugin for API changes
- Implement `#[jni_export]` proc-macro in `sysand-macros` for JNI name generation

### Phase 3: JS/WASM expansion

- Instance-based API with constructor config
- Add: info, add/remove, include/exclude, env operations, sources
- Browser-first; Node.js backend as future work

### Phase 4: Consistency audit & cross-binding tests

- Error type alignment verification
- Write cross-language test suite (same operations, same assertions)
- Document escape hatches (`_run_cli` in Python, similar in Java/JS)

---

## Resolved Design Decisions

**Q1: Info mutation API shape?**
→ **Top-level typed functions** (`sysand.info_set_name()`, `sysand.info_set_version()`).
The callable-plus-namespace pattern (`sysand.info.set_name()`) breaks type checkers,
`help()`, `inspect.signature()`, and IDE autocompletion. Field-specific flags
(`no_semver`, `no_spdx`) require typed methods, not string dispatch.

**Q2: JS target Node.js?**
→ **Yes, but later.** Ship browser WASM first. Add Node.js as separate entry point with
conditional exports in `package.json`. Do not try to abstract storage backends in
user-facing code.

**Q3: Version bindings independently?**
→ **Yes.** Track core library version (same major). Bindings can lag on minor/patch
without blocking CLI releases.

**Q4: Python `init()` param order?**
→ **`init(path=".")` with keyword-only name/version.** Matches CLI where path is the
only positional arg. All functions make `path` keyword-only to prevent silent
positional argument swaps during migration.

**Q5: OOP `Project` object vs functional?**
→ **Functional for now.** Maps directly to CLI commands. OOP can be layered on top later
as a convenience wrapper without breaking the functional API.

**Q6: Return type naming?**
→ **`InterchangeProject` everywhere.** Same name in Python, Java, and JS. Avoids
confusion when users switch between languages or read cross-language examples.

**Q7: Java inner classes vs top-level?**
→ **Inner classes** (`Sysand.Env`, `Sysand.Info`). JNI `_00024` mangling is handled
by the `#[jni_export]` proc-macro, so Rust developers never write mangled names.
Inner classes give a cleaner Java API: `Sysand.Env.create()` reads naturally.

**Q8: Java `build()` auto-detection?**
→ **Keep explicit `buildProject`/`buildWorkspace`**. Auto-detection is fine for CLI
(can prompt user), wrong for library API where explicitness is valued. The Maven
plugin already uses the explicit methods.

**Q9: Shared config pattern?**
→ **`Session` object** (boto3 pattern), not a context manager. Thread-safe by
construction, no module-level state, no scoping ambiguity.

---

## Required Core Library Changes

The core library has a solid trait-based architecture (`ProjectRead`/`ProjectMut`,
`ReadEnvironment`/`WriteEnvironment`, `ResolveRead`). Most command functions are
generic over these traits, making them reusable across bindings. However, several
gaps and ergonomic issues need to be addressed before the binding API can be
fully implemented.

### Current Core Command Readiness

| Binding Function | Core Function                                | Status                                                                    |
| ---------------- | -------------------------------------------- | ------------------------------------------------------------------------- |
| `init`           | `do_init_ext<P: ProjectMut>`                 | Ready (generic)                                                           |
| `add`            | `do_add<P: ProjectMut>`                      | Ready (generic)                                                           |
| `remove`         | `do_remove<P: ProjectMut>`                   | Ready (generic)                                                           |
| `include`        | `do_include<P: ProjectMut>`                  | Ready (generic)                                                           |
| `exclude`        | `do_exclude<P: ProjectMut>`                  | Ready (generic)                                                           |
| `info` (local)   | `do_info_project<P: ProjectRead>`            | Ready (generic)                                                           |
| `info` (remote)  | `do_info<R: ResolveRead>`                    | Ready (generic)                                                           |
| `env.create`     | `do_env_local_dir` / `do_env_memory`         | Ready (both variants)                                                     |
| `env.install`    | `do_env_install_project<P, E>`               | Ready (generic)                                                           |
| `env.uninstall`  | `do_env_uninstall<E: WriteEnvironment>`      | Ready (generic)                                                           |
| `env.list`       | `do_env_list<E: ReadEnvironment>`            | Ready (generic)                                                           |
| `sources`        | `do_sources_project_no_deps<P: ProjectRead>` | Ready (generic)                                                           |
| `build`          | `do_build_kpar<P: ProjectRead>`              | Ready (filesystem-gated)                                                  |
| `project_root`   | `do_root`                                    | Ready (filesystem-gated)                                                  |
| `lock`           | `do_lock_projects<PI, PD, R>`                | **Needs facade** — 3 generic type params + complex errors                 |
| `sync`           | `do_sync`                                    | **Needs facade** — 11 generic type params, 6 closure factories            |
| `clone`          | _(no single function)_                       | **Missing** — CLI assembles from discover + clone_project + lock + sync   |
| `info` mutations | _(no command functions)_                     | **Missing** — CLI mutates raw types directly                              |
| `env.sources`    | _(no single function)_                       | **Missing** — CLI assembles from candidate_projects + sources + find_deps |

### Change 1: Convenience Constructors

`LocalSrcProject { nominal_path: None, project_path: path.into() }` appears **11 times**
in the Python binding alone. Every binding repeats this.

```rust
// core/src/project/local_src.rs
impl LocalSrcProject {
    /// Open a project at the given path. Convenience for bindings.
    pub fn open<P: Into<Utf8PathBuf>>(path: P) -> Self {
        Self { nominal_path: None, project_path: path.into() }
    }
}
```

### Change 2: Resolver Builder

Resolver construction is ~15 lines of identical boilerplate duplicated across Python
and Java bindings (tokio runtime, reqwest client, URL parsing, `standard_resolver()`,
`Arc::new(Unauthenticated {})`). Extract to core:

```rust
// core/src/resolve/builder.rs
#[cfg(all(feature = "filesystem", feature = "networking"))]
pub struct ResolverBuilder<Policy: HTTPAuthentication = Unauthenticated> {
    relative_root: Option<Utf8PathBuf>,
    local_env_path: Option<Utf8PathBuf>,   // for local env resolution
    index_urls: Vec<Url>,
    default_index_urls: Vec<Url>,
    no_index: bool,
    runtime: Option<Arc<tokio::runtime::Runtime>>,  // inject or auto-create
    client: Option<ClientWithMiddleware>,            // inject or auto-create
    auth: Arc<Policy>,
}

impl ResolverBuilder<Unauthenticated> {
    pub fn new() -> Self { ... }
}

impl<Policy: HTTPAuthentication> ResolverBuilder<Policy> {
    pub fn relative_root(mut self, path: Utf8PathBuf) -> Self { ... }
    pub fn local_env_path(mut self, path: Utf8PathBuf) -> Self { ... }
    pub fn index(mut self, urls: Vec<Url>) -> Self { ... }
    pub fn default_index(mut self, urls: Vec<Url>) -> Self { ... }
    pub fn no_index(mut self) -> Self { ... }
    pub fn runtime(mut self, rt: Arc<tokio::runtime::Runtime>) -> Self { ... }
    pub fn client(mut self, client: ClientWithMiddleware) -> Self { ... }

    pub fn auth<P: HTTPAuthentication>(self, auth: Arc<P>)
        -> ResolverBuilder<P> { ... }

    pub fn build(self) -> Result<StandardResolver<Policy>, ResolverBuildError> {
        // Uses injected runtime/client or creates defaults
        // Calls standard_resolver() with all parameters
    }
}
```

Key design points:

- **Generic over `Policy`** — defaults to `Unauthenticated`, typed auth via `.auth()`
- **Optional runtime injection** — prevents "cannot start runtime within runtime"
  panic when called from async contexts
- **Optional client injection** — supports custom middleware (retries, proxies)
- **`local_env_path`** — the real `standard_resolver()` takes this parameter;
  omitting it was an error in the original proposal
- **Feature-gated** `#[cfg(all(feature = "filesystem", feature = "networking"))]`
  matching `StandardResolver`'s own gate

This maps directly to the binding-level `ResolveOptions` type — each binding just
converts its language-specific options into a `ResolverBuilder`.

### Change 3: Info/Metadata Mutation Commands

The CLI handles mutations by directly editing `InterchangeProjectInfoRaw` /
`InterchangeProjectMetadataRaw` fields and calling `put_info()`/`put_meta()`. There
are no command-level functions. Add them:

Note: some fields live in **info** (name, version, license, etc.) and some in
**metadata** (metamodel, includes_derived, includes_implied). The functions
abstract this — callers do not need to know which file a field lives in.

The read-modify-write cycle is **not atomic**: if another process writes between
`get_info` and `put_info`, changes are lost. This matches the CLI's existing
behavior and should be documented.

```rust
// core/src/commands/info.rs (additions)

/// Error type for project field mutations.
/// Single generic parameter matches existing patterns (InfoError, CanonicalizationError).
pub enum ProjectFieldError<E: ErrorBound> {
    Read(E),
    MissingInfo,
    MissingMeta,
    Validation(InterchangeProjectValidationError),  // reuse existing type
    Write(E),
}

// Info field mutations (read info → mutate → put info)
pub fn do_set_name<P: ProjectMut>(
    project: &mut P, name: String,
) -> Result<(), ProjectFieldError<P::Error>>

pub fn do_set_version<P: ProjectMut>(
    project: &mut P, version: String, no_semver: bool,
) -> Result<(), ProjectFieldError<P::Error>>

pub fn do_set_license<P: ProjectMut>(
    project: &mut P, license: Option<String>, no_spdx: bool,
) -> Result<(), ProjectFieldError<P::Error>>

pub fn do_set_description<P: ProjectMut>(
    project: &mut P, description: Option<String>,
) -> Result<(), ProjectFieldError<P::Error>>

pub fn do_set_website<P: ProjectMut>(
    project: &mut P, website: Option<String>,
) -> Result<(), ProjectFieldError<P::Error>>

// Metadata field mutations (read meta → mutate → put meta)
pub fn do_set_metamodel<P: ProjectMut>(
    project: &mut P,
    kind: Option<MetamodelKind>,      // sysml | kerml
    release: Option<String>,           // YYYYMMDD
    custom: Option<String>,            // arbitrary metamodel string
) -> Result<(), ProjectFieldError<P::Error>>

pub fn do_set_includes_derived<P: ProjectMut>(
    project: &mut P, value: Option<bool>,
) -> Result<(), ProjectFieldError<P::Error>>

pub fn do_set_includes_implied<P: ProjectMut>(
    project: &mut P, value: Option<bool>,
) -> Result<(), ProjectFieldError<P::Error>>

// List field mutations (info)
pub fn do_add_maintainer<P: ProjectMut>(
    project: &mut P, maintainer: String,
) -> Result<(), ProjectFieldError<P::Error>>

pub fn do_remove_maintainer<P: ProjectMut>(
    project: &mut P, index: usize,       // 0-based; bindings convert from language convention
) -> Result<(), ProjectFieldError<P::Error>>

pub fn do_set_maintainers<P: ProjectMut>(
    project: &mut P, maintainers: Vec<String>,
) -> Result<(), ProjectFieldError<P::Error>>

pub fn do_add_topic<P: ProjectMut>(
    project: &mut P, topic: String,
) -> Result<(), ProjectFieldError<P::Error>>

pub fn do_remove_topic<P: ProjectMut>(
    project: &mut P, index: usize,       // 0-based
) -> Result<(), ProjectFieldError<P::Error>>

pub fn do_set_topics<P: ProjectMut>(
    project: &mut P, topics: Vec<String>,
) -> Result<(), ProjectFieldError<P::Error>>
```

All generic over `ProjectMut` — works with any storage backend.

Note: the CLI currently does **no** validation on set operations (writes whatever
string you give it). These core functions **add** validation (semver, SPDX) unless
`no_semver`/`no_spdx` is set. This is new behavior, not just a refactor.

### Change 4: Sync Facade

`do_sync` has 12 generic type parameters and takes 5 optional closure factories for
creating storage backends (local src, remote src, local kpar, remote kpar, remote
git). **It does NOT take a resolver** — the resolver is used during _lock_, not
during _sync_. The closures create `ProjectRead` storage from lock source entries.

A filesystem-only facade that passes `None` for remote factories would fail on any
lockfile with remote dependencies (which is most real projects). The useful facade
must handle both local and remote sources:

```rust
// core/src/commands/sync.rs (addition)
//
// Verified against the CLI's `command_sync` (sysand/src/commands/sync.rs),
// which is the ONLY caller of do_sync. It passes 5 closures:
//   1. local src:   |path| LocalSrcProject { nominal_path, project_path: root.join(path) }
//   2. remote src:  |url|  ReqwestSrcProjectAsync { client, url, auth }.to_tokio_sync(rt)
//   3. local kpar:  |path| LocalKParProject::new_guess_root_nominal(root.join(path), path)
//   4. remote kpar: |url|  ReqwestKparDownloadedProject::new_guess_root(url, client, auth)
//                           .to_tokio_sync(rt)
//   5. remote git:  |url|  GixDownloadedProject::new(url)
//
// command_sync is called from 5 CLI locations: sync, env install, env add, add, clone.
// This facade eliminates duplication in both bindings AND the CLI.

#[cfg(all(feature = "filesystem", feature = "networking"))]
pub fn do_sync_filesystem<Policy: HTTPAuthentication>(
    lock: &Lock,
    project_root: &Utf8Path,       // needed by local closures to resolve relative paths
    env_path: &Utf8Path,
    runtime: Arc<tokio::runtime::Runtime>,
    client: ClientWithMiddleware,
    auth_policy: Arc<Policy>,
    provided_iris: &HashMap<String, Vec<InMemoryProject>>,
) -> Result<(), SyncError<url::ParseError, GixDownloadedError>> {
    let mut env = LocalDirectoryEnvironment::new(env_path);
    let root = project_root.to_path_buf();
    do_sync(
        lock,
        &mut env,
        Some(|src_path: &Utf8Path| LocalSrcProject {
            nominal_path: Some(src_path.to_path_buf()),
            project_path: root.join(src_path),
        }),
        Some({
            let (c, r, a) = (client.clone(), runtime.clone(), auth_policy.clone());
            move |remote_src: String| -> Result<_, url::ParseError> {
                Ok(ReqwestSrcProjectAsync {
                    client: c.clone(), url: Url::parse(&remote_src)?,
                    auth_policy: a.clone(),
                }.to_tokio_sync(r.clone()))
            }
        }),
        Some({
            let root = root.clone();
            move |kpar_path: &Utf8Path| {
                LocalKParProject::new_guess_root_nominal(
                    root.join(kpar_path), kpar_path,
                ).unwrap()
            }
        }),
        Some({
            let (c, r, a) = (client.clone(), runtime.clone(), auth_policy.clone());
            move |remote_kpar: String| -> Result<_, url::ParseError> {
                Ok(ReqwestKparDownloadedProject::new_guess_root(
                    Url::parse(&remote_kpar)?, c.clone(), a.clone(),
                ).unwrap().to_tokio_sync(r.clone()))
            }
        }),
        Some(|remote_git: String| GixDownloadedProject::new(remote_git)),
        provided_iris,
    )
}
```

Key design points:

- **Closures match the CLI exactly** — verified against `sysand/src/commands/sync.rs`
- **Generic over `Policy: HTTPAuthentication`** — not `dyn`, matches the CLI pattern
- **Takes `project_root`** — local src/kpar closures need it to resolve relative paths
- **Concrete error types** (`url::ParseError`, `GixDownloadedError`) — matches CLI
- **Feature-gated** `filesystem + networking`
- **Replaces `command_sync`** — the CLI's 5 call sites can all use this facade too,
  eliminating duplication across both bindings and CLI

### Change 5: Clone Orchestration

No `do_clone` exists — the CLI assembles clone from `discover_project` +
`env::clone_project` + `do_lock_extend` + `do_sync`. Add:

```rust
// core/src/commands/clone.rs (new file)
#[cfg(feature = "filesystem")]
pub fn do_clone<P: AsRef<Utf8Path>>(
    locator: &str,
    target: P,
    version: Option<&str>,
    resolver: &impl ResolveRead,
    no_deps: bool,
) -> Result<LocalSrcProject, CloneError> {
    // 1. Resolve locator (auto-detect IRI vs path)
    // 2. Copy project to target
    // 3. If !no_deps: lock + sync
}
```

### Change 6: Environment Sources Orchestration

Currently assembled ad-hoc in Python binding from `candidate_projects()` +
`do_sources_local_src_project_no_deps()` + `find_project_dependencies()`. Add:

```rust
// core/src/commands/sources.rs (addition)
pub fn do_sources_env<E: ReadEnvironment>(
    env: &E,
    iri: &str,
    version: Option<&str>,
    include_deps: bool,
    provided_iris: &HashMap<String, Vec<InMemoryProject>>,
) -> Result<Vec<Utf8UnixPathBuf>, EnvSourcesError<E::ReadError>> {
    // 1. Find project in environment
    // 2. Get sources for that project
    // 3. If include_deps: find_project_dependencies + collect sources
}
```

### Implementation Order

These core changes should be done **before** binding work, as they unblock all
bindings simultaneously:

1. **Convenience constructors** (Change 1) — trivial, immediate cleanup
2. **Info mutations** (Change 3) — straightforward, unblocks `info.set_*` in all bindings
3. **Resolver builder** (Change 2) — medium effort, eliminates boilerplate in all bindings
4. **Env sources orchestration** (Change 6) — small, unblocks `env.sources` in all bindings
5. **Sync facade** (Change 4) — medium effort, unblocks `lock`/`sync` in all bindings
6. **Clone orchestration** (Change 5) — largest effort, unblocks `clone` in all bindings

### Binding Boilerplate After Core Changes

With these core changes, each binding function becomes a thin wrapper:

```rust
// Example: Python add() after core changes
#[pyfunction]
fn do_add_py(py: Python, path: String, iri: String, version: Option<String>) -> PyResult<()> {
    py.detach(|| {                                    // Release GIL for I/O
        let mut project = LocalSrcProject::open(path);  // Change 1
        do_add(&mut project, iri, version)
            .map_err(|e| SysandError::from(e))           // Shared error mapping
    })?;
    Ok(())
}

// Example: Python lock() after core changes
#[pyfunction]
fn do_lock_py(py: Python, path: String, resolve_opts: PyResolveOptions) -> PyResult<()> {
    py.detach(|| {                                    // Release GIL for network I/O
        let resolver = ResolverBuilder::new()         // Change 2
            .index(resolve_opts.index_urls())
            .build()?;
        let project_root = do_root(&path)?;
        do_lock_local_editable(&path, &project_root, resolver)
            .map_err(|e| SysandError::from(e))
    })?;
    Ok(())
}
```

---

## Validated Gaps (from E2E workflow analysis)

These gaps were identified by walking through real user workflows against the
proposed API:

1. **Workspace management** — No API for creating, reading, or modifying
   workspaces. Only `build_workspace()` acknowledges they exist. Missing:
   `workspace.init()`, `workspace.list()`, `workspace.add_project()`.
   Consider adding in Phase 1 or 2.

2. **Lockfile introspection** — No way to read resolved dependency versions from
   the lockfile. After `lock()`, users cannot verify what version was resolved.
   Consider: `sysand.lock_info(path=".") -> LockInfo`.

3. **`new()` directory creation** — Old `new()` created the target directory;
   `init()` does not. Document this in migration guide. Consider adding
   `mkdir=True` parameter to `init()`.

4. **`include()` partial failure** — If processing fails on the 3rd of 5 files,
   the first 2 are already included. No way to know which succeeded. Consider
   returning `list[Path]` of successfully included files, or adding a
   `succeeded: list[Path]` field to the exception.

5. **`info_set_*` batch update** — Setting 4 fields requires 4 read-modify-write
   cycles to disk. Consider adding `sysand.info_update(path=".", name=...,
description=..., license=...)` that does a single read-modify-write.

6. **`workspace_root()`** — `project_root()` exists but no workspace equivalent.

---

## Known Gaps (to address post-Phase 4)

- **Authentication**: Bindings currently hardcode `Unauthenticated`. The
  `ResolverBuilder` now supports typed auth policies, but bindings need to expose
  auth configuration (basic, bearer, keyring) through `ResolveOptions` or `Session`.
- **Async Python**: All blocking functions should document that they should be called
  via `asyncio.to_thread()` in async applications. Long-term, consider
  `pyo3-async-runtimes` for native async support. Currently, each Python call
  creates a new tokio runtime — should share one (matching the Java fix).
- **Progress/cancellation**: Long-running ops (clone, sync) need progress callbacks
  or cancellation tokens for library consumers. Java's `Thread.interrupt()` has no
  path to cancel a blocked JNI call.
- **Config file support**: CLI reads `sysand.toml`. Bindings should optionally accept
  a config path or `no_config=True`, mirroring CLI's `--config-file`/`--no-config`.
- **JNI glue growth**: The `#[jni_export]` proc-macro handles name generation, but
  each JNI method still requires ~30-80 lines of argument extraction and error
  mapping. Consider generating more of this boilerplate as the method count grows.
