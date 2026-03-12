# Python API Shape

Date: 2026-03-12
Status: Projection of canonical Rust API

## Projection Principles

- Python surface mirrors Rust module structure.
- Required operands remain positional.
- Optional modifiers are keyword-only.
- Shared option groups are dataclasses.
- No Python-only ad hoc operations.

## Package Layout

```text
sysand
  project
    init, show, root, clone
    source: add, remove, list
    info:
      name: get, set
      description: get, set, clear
      version: get, set
      license: get, set, clear
      website: get, set, clear
      maintainer: list, set, add, remove, clear
      topic: list, set, add, remove, clear
    metadata:
      created: get
      index: list
      checksum: list
      metamodel: get, set_standard, set_custom, clear
      includes_derived: get, set, clear
      includes_implied: get, set, clear
  dependency: add, remove, list
  lock: update
  env: create, sync, install, uninstall, list
  env.source: list
  build: project, workspace
  resolve: show
```

## Shared Types

```python
from dataclasses import dataclass
from pathlib import Path
from enum import Enum
from typing import Sequence

class IndexMode(Enum):
    DEFAULT = "default"
    NONE = "none"

class DependencyMode(Enum):
    ALL = "all"
    NONE = "none"

class UpdateMode(Enum):
    MANIFEST = "manifest"
    LOCK = "lock"
    SYNC = "sync"

class SourceKind(Enum):
    AUTO_PATH = "auto-path"
    AUTO_URL = "auto-url"
    EDITABLE = "editable"
    LOCAL_SRC = "local-src"
    LOCAL_KPAR = "local-kpar"
    REMOTE_SRC = "remote-src"
    REMOTE_KPAR = "remote-kpar"
    REMOTE_GIT = "remote-git"

@dataclass
class ResolveOptions:
    index_mode: IndexMode = IndexMode.DEFAULT
    default_index: Sequence[str] = ()
    index: Sequence[str] = ()
    include_std: bool = False

@dataclass
class SourceSpec:
    kind: SourceKind
    value: str

@dataclass
class ProjectRef:
    path: str | Path

@dataclass
class WorkspaceRef:
    path: str | Path

@dataclass
class EnvRef:
    path: str | Path
```

## Signature Conventions

- first required operand(s) are positional
- all optional settings are keyword-only using `*`
- selectors default only in Python adapter (`project=Path(".")`, `env=Path("sysand_env")`)
- list removal indexes are 0-based

Examples:

```python
def add(
    iri: str,
    version_req: str | None = None,
    *,
    project: str | Path = ".",
    source: SourceSpec | None = None,
    update: UpdateMode = UpdateMode.SYNC,
    resolve: ResolveOptions | None = None,
) -> MutationResult: ...


def list(*, project: str | Path = ".") -> list[UsageEntry]: ...


def install(
    iri: str,
    version_req: str | None = None,
    *,
    env: str | Path = "sysand_env",
    source: SourceSpec | None = None,
    allow_overwrite: bool = False,
    allow_multiple: bool = False,
    dependency_mode: DependencyMode = DependencyMode.ALL,
    resolve: ResolveOptions | None = None,
) -> EnvInstallResult: ...
```

## Mapping Rules From Rust

- Rust module path `project::info::name::set` -> `sysand.project.info.name.set(...)`
- Rust `UpdateMode` -> Python `UpdateMode` enum
- Rust `ResolveOptions` -> Python `ResolveOptions` dataclass
- Rust `Result<T, SysandError>` -> return `T` or raise `SysandError`

## Error Model

```python
class SysandError(Exception):
    code: ErrorCode
    details: dict[str, str]

class InvalidInputError(SysandError): ...
class NotFoundError(SysandError): ...
class AlreadyExistsError(SysandError): ...
class ConflictError(SysandError): ...
class ResolveFailedError(SysandError): ...
class ValidationFailedError(SysandError): ...
class IoFailedError(SysandError): ...
class AuthenticationFailedError(SysandError): ...
class PermissionDeniedError(SysandError): ...
class InternalError(SysandError): ...
```

Error subclass selection is mechanical from Rust `ErrorCode`; no hand-written per-command translation tables.

## Mapping Awkwardness Review and Fixes

Issue: legacy flag-verb `info` operations would force names like `info_set_name`.

- fix: explicit path namespaces (`project.info.name.set`) preserve command semantics without ad hoc names.

Issue: negative booleans (`no_lock`, `no_sync`, `no_deps`) read poorly in Python calls.

- fix: positive enums (`update`, `dependency_mode`) produce readable call sites.

Issue: variable return type for local-vs-remote info lookup.

- fix: split `project.show()` and `resolve.show()`; each has one return shape.
