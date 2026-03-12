# Java API Shape

Date: 2026-03-12
Status: Projection of canonical Rust API

## Projection Principles

- Java surface follows Rust operation model, grouped by namespaces.
- Required operands stay as regular parameters.
- Optional modifiers are carried by options objects/builders.
- Avoid overload explosion and boolean-heavy signatures.

## Package and Class Structure

```text
com.sensmetry.sysand
  SysandClient
  api/
    ProjectApi
    ProjectSourceApi
    ProjectInfoApi
    ProjectMetadataApi
    DependencyApi
    LockApi
    EnvApi
    EnvSourceApi
    BuildApi
    ResolveApi
  model/
    ProjectRef, WorkspaceRef, EnvRef
    ResolveOptions, SourceSpec
    MutationResult, ProjectSnapshot, BuildArtifactResult, ...
  errors/
    SysandException, ErrorCode
```

## Entry Point

```java
SysandClient client = SysandClient.create();

client.project().show(new ProjectRef("."));
client.dependency().add(
    "urn:pkg",
    null,
    new DependencyAddOptions()
        .setProject(new ProjectRef("."))
        .setUpdate(UpdateMode.SYNC)
);
```

## Namespace Access Pattern

- `client.project().init(...)`
- `client.project().source().list(...)`
- `client.project().info().name().set(...)`
- `client.project().metadata().metamodel().setStandard(...)`
- `client.dependency().list(...)`
- `client.env().install(...)`
- `client.resolve().show(...)`

Each path maps directly to one Rust operation.

## Method and Options Conventions

- method names: `camelCase`
- enum names: `PascalCase` (`UpdateMode`, `DependencyMode`, `IndexMode`)
- options classes: mutable builders with fluent setters
- no nullable boolean polarity inversions for behavior modes

Example signatures:

```java
public interface DependencyApi {
    MutationResult add(String iri, String versionReq, DependencyAddOptions options) throws SysandException;
    MutationResult remove(String iri, DependencyRemoveOptions options) throws SysandException;
    ListFieldResult<UsageEntry> list(DependencyListOptions options) throws SysandException;
}

public interface ResolveApi {
    ResolveMatchesResult show(String iriOrUrl, ResolveShowOptions options) throws SysandException;
}

public interface EnvApi {
    EnvSyncResult sync(EnvSyncOptions options) throws SysandException;
    EnvInstallResult install(String iri, String versionReq, EnvInstallOptions options) throws SysandException;
}
```

## Required Option Objects

- `ResolveOptions`
- `DependencyAddOptions`
- `DependencyRemoveOptions`
- `DependencyListOptions`
- `EnvInstallOptions`
- `EnvSyncOptions`
- `BuildProjectOptions`
- `BuildWorkspaceOptions`
- `ProjectSourceListOptions`

## Error Mapping

```java
public class SysandException extends Exception {
    private final ErrorCode code;
    private final Map<String, String> details;
    // getters
}
```

`ErrorCode` mirrors Rust exactly. Java wrappers do not invent command-specific exception classes beyond optional convenience subclasses.

## Mapping Awkwardness Review and Fixes

Issue: Java lacks named parameters, so flat optional argument lists become unreadable.

- fix: force option objects for every operation with more than one optional modifier.

Issue: legacy local-vs-remote `info` behavior would require overloaded return types.

- fix: separate `project().show(...)` and `resolve().show(...)` APIs.

Issue: list mutation commands previously implied human numbering.

- fix: standardize to zero-based `int index` in all remove methods.
