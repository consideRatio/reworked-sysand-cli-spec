# Canonical Rust API

Date: 2026-03-12
Status: Canonical operation model for CLI/Python/Java projection

## Source-of-Truth Contract

The Rust API is canonical. CLI, Python, and Java are adapters over these operations and types.

- operation names are verbs under noun modules
- each CLI command maps to exactly one Rust operation
- option groups are shared structs, not repeated booleans
- structured results and typed errors are required

## Module Layout

```text
sysand_api
  project
    init
    show
    root
    clone
    source::{add, remove, list}
    info::{name, description, version, license, website, maintainer, topic}
    metadata::{created, index, checksum, metamodel, includes_derived, includes_implied}
  dependency::{add, remove, list}
  lock::update
  env::{create, sync, install, uninstall, list}
  env::source::list
  build::{project, workspace}
  resolve::show
  blocking::<same modules>  // sync wrappers for async operations
```

## Common Types

### Selectors

```rust
pub struct ProjectRef {
    pub path: camino::Utf8PathBuf,
}

pub struct WorkspaceRef {
    pub path: camino::Utf8PathBuf,
}

pub struct EnvRef {
    pub path: camino::Utf8PathBuf,
}
```

### Shared Options

```rust
pub enum IndexMode {
    Default,
    None,
}

pub struct ResolveOptions {
    pub index_mode: IndexMode,
    pub default_index: Vec<url::Url>,
    pub index: Vec<url::Url>,
    pub include_std: bool,
}

pub enum DependencyMode {
    All,
    None,
}

pub enum UpdateMode {
    Manifest,
    Lock,
    Sync,
}

pub enum SourceKind {
    AutoPath,
    AutoUrl,
    Editable,
    LocalSrc,
    LocalKpar,
    RemoteSrc,
    RemoteKpar,
    RemoteGit,
}

pub struct SourceSpec {
    pub kind: SourceKind,
    pub value: String,
}
```

### Result Envelopes

```rust
pub struct MutationResult {
    pub changed: bool,
    pub warnings: Vec<String>,
}

pub struct ScalarFieldResult<T> {
    pub value: T,
}

pub struct ListFieldResult<T> {
    pub values: Vec<T>,
}
```

Domain objects (`ProjectSnapshot`, `InterchangeProjectInfo`, `InterchangeProjectMetadata`, `UsageEntry`, `SourceEntry`, `BuildArtifact`, `ResolvedProject`) are shared across operations.

## Operation Catalog

Each operation below has one stable input and one stable output.

### Project

```rust
pub fn init(input: ProjectInitInput) -> Result<ProjectInitResult, SysandError>;
pub fn show(input: ProjectShowInput) -> Result<ProjectSnapshot, SysandError>;
pub fn root(input: ProjectRootInput) -> Result<PathResult, SysandError>;
pub async fn clone(input: ProjectCloneInput) -> Result<ProjectCloneResult, SysandError>;
```

```rust
pub fn source::add(input: ProjectSourceAddInput) -> Result<MutationResult, SysandError>;
pub fn source::remove(input: ProjectSourceRemoveInput) -> Result<MutationResult, SysandError>;
pub fn source::list(input: ProjectSourceListInput) -> Result<ListFieldResult<SourceEntry>, SysandError>;
```

Info fields:

```rust
pub fn info::name::get(input: ProjectFieldGetInput) -> Result<ScalarFieldResult<String>, SysandError>;
pub fn info::name::set(input: ProjectNameSetInput) -> Result<ScalarFieldResult<String>, SysandError>;

pub fn info::description::get(input: ProjectFieldGetInput) -> Result<ScalarFieldResult<Option<String>>, SysandError>;
pub fn info::description::set(input: ProjectDescriptionSetInput) -> Result<ScalarFieldResult<Option<String>>, SysandError>;
pub fn info::description::clear(input: ProjectFieldClearInput) -> Result<MutationResult, SysandError>;

pub fn info::version::get(input: ProjectFieldGetInput) -> Result<ScalarFieldResult<String>, SysandError>;
pub fn info::version::set(input: ProjectVersionSetInput) -> Result<ScalarFieldResult<String>, SysandError>;

pub fn info::license::get(input: ProjectFieldGetInput) -> Result<ScalarFieldResult<Option<String>>, SysandError>;
pub fn info::license::set(input: ProjectLicenseSetInput) -> Result<ScalarFieldResult<Option<String>>, SysandError>;
pub fn info::license::clear(input: ProjectFieldClearInput) -> Result<MutationResult, SysandError>;

pub fn info::website::get(input: ProjectFieldGetInput) -> Result<ScalarFieldResult<Option<String>>, SysandError>;
pub fn info::website::set(input: ProjectWebsiteSetInput) -> Result<ScalarFieldResult<Option<String>>, SysandError>;
pub fn info::website::clear(input: ProjectFieldClearInput) -> Result<MutationResult, SysandError>;

pub fn info::maintainer::list(input: ProjectFieldGetInput) -> Result<ListFieldResult<String>, SysandError>;
pub fn info::maintainer::set(input: ProjectMaintainerSetInput) -> Result<ListFieldResult<String>, SysandError>;
pub fn info::maintainer::add(input: ProjectMaintainerAddInput) -> Result<MutationResult, SysandError>;
pub fn info::maintainer::remove(input: ProjectMaintainerRemoveInput) -> Result<MutationResult, SysandError>;
pub fn info::maintainer::clear(input: ProjectFieldClearInput) -> Result<MutationResult, SysandError>;

pub fn info::topic::list(input: ProjectFieldGetInput) -> Result<ListFieldResult<String>, SysandError>;
pub fn info::topic::set(input: ProjectTopicSetInput) -> Result<ListFieldResult<String>, SysandError>;
pub fn info::topic::add(input: ProjectTopicAddInput) -> Result<MutationResult, SysandError>;
pub fn info::topic::remove(input: ProjectTopicRemoveInput) -> Result<MutationResult, SysandError>;
pub fn info::topic::clear(input: ProjectFieldClearInput) -> Result<MutationResult, SysandError>;
```

Metadata fields:

```rust
pub fn metadata::created::get(input: ProjectFieldGetInput) -> Result<ScalarFieldResult<chrono::DateTime<chrono::Utc>>, SysandError>;
pub fn metadata::index::list(input: ProjectFieldGetInput) -> Result<ListFieldResult<IndexEntry>, SysandError>;
pub fn metadata::checksum::list(input: ProjectFieldGetInput) -> Result<ListFieldResult<ChecksumEntry>, SysandError>;

pub fn metadata::metamodel::get(input: ProjectFieldGetInput) -> Result<ScalarFieldResult<Option<MetamodelRef>>, SysandError>;
pub fn metadata::metamodel::set_standard(input: MetamodelSetStandardInput) -> Result<ScalarFieldResult<Option<MetamodelRef>>, SysandError>;
pub fn metadata::metamodel::set_custom(input: MetamodelSetCustomInput) -> Result<ScalarFieldResult<Option<MetamodelRef>>, SysandError>;
pub fn metadata::metamodel::clear(input: ProjectFieldClearInput) -> Result<MutationResult, SysandError>;

pub fn metadata::includes_derived::get(input: ProjectFieldGetInput) -> Result<ScalarFieldResult<Option<bool>>, SysandError>;
pub fn metadata::includes_derived::set(input: ProjectBoolFieldSetInput) -> Result<ScalarFieldResult<Option<bool>>, SysandError>;
pub fn metadata::includes_derived::clear(input: ProjectFieldClearInput) -> Result<MutationResult, SysandError>;

pub fn metadata::includes_implied::get(input: ProjectFieldGetInput) -> Result<ScalarFieldResult<Option<bool>>, SysandError>;
pub fn metadata::includes_implied::set(input: ProjectBoolFieldSetInput) -> Result<ScalarFieldResult<Option<bool>>, SysandError>;
pub fn metadata::includes_implied::clear(input: ProjectFieldClearInput) -> Result<MutationResult, SysandError>;
```

### Dependency, Lock, Env, Build, Resolve

```rust
pub async fn dependency::add(input: DependencyAddInput) -> Result<MutationResult, SysandError>;
pub fn dependency::remove(input: DependencyRemoveInput) -> Result<MutationResult, SysandError>;
pub fn dependency::list(input: DependencyListInput) -> Result<ListFieldResult<UsageEntry>, SysandError>;

pub async fn lock::update(input: LockUpdateInput) -> Result<LockUpdateResult, SysandError>;

pub fn env::create(input: EnvCreateInput) -> Result<EnvCreateResult, SysandError>;
pub async fn env::sync(input: EnvSyncInput) -> Result<EnvSyncResult, SysandError>;
pub async fn env::install(input: EnvInstallInput) -> Result<EnvInstallResult, SysandError>;
pub fn env::uninstall(input: EnvUninstallInput) -> Result<MutationResult, SysandError>;
pub fn env::list(input: EnvListInput) -> Result<EnvironmentListResult, SysandError>;
pub fn env::source::list(input: EnvSourceListInput) -> Result<ListFieldResult<SourceEntry>, SysandError>;

pub fn build::project(input: BuildProjectInput) -> Result<BuildArtifactResult, SysandError>;
pub fn build::workspace(input: BuildWorkspaceInput) -> Result<BuildArtifactsResult, SysandError>;

pub async fn resolve::show(input: ResolveShowInput) -> Result<ResolveMatchesResult, SysandError>;
```

## Error Model

```rust
pub struct SysandError {
    pub code: ErrorCode,
    pub message: String,
    pub details: std::collections::BTreeMap<String, String>,
}

pub enum ErrorCode {
    InvalidInput,
    NotFound,
    AlreadyExists,
    Conflict,
    ResolveFailed,
    ValidationFailed,
    IoFailed,
    AuthenticationFailed,
    PermissionDenied,
    Internal,
}
```

Rules:

- no operation returns `String` errors
- no operation panics for user input errors
- all binding layers expose `ErrorCode` unchanged

## Conventions

### Naming

- modules are nouns (`project`, `env`, `resolve`)
- functions are verbs (`show`, `add`, `clear`, `update`)
- input structs end with `Input`
- option groups end with `Options`
- list/scalar wrappers end with `Result`

### Sync/Async

- async for operations that can perform network resolution or multi-source IO (`clone`, `dependency::add`, `lock::update`, `env::sync`, `env::install`, `resolve::show`)
- sync for pure local file mutations and reads
- `blocking` module mirrors async operations for non-async callers

### Fallible Pattern

- every operation returns `Result<T, SysandError>`
- no hidden global state in operation signatures (selectors are explicit)
- CLI adapters may provide convenience defaults, but canonical operations require explicit selectors
