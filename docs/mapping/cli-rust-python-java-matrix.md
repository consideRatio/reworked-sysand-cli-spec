# CLI -> Rust -> Python -> Java Mapping Matrix

Date: 2026-03-12

## Matrix

| CLI command | Canonical Rust operation | Python projection | Java projection | Return shape |
| --- | --- | --- | --- | --- |
| `project init` | `project::init` | `sysand.project.init` | `client.project().init` | `ProjectInitResult` |
| `project show` | `project::show` | `sysand.project.show` | `client.project().show` | `ProjectSnapshot` |
| `project root` | `project::root` | `sysand.project.root` | `client.project().root` | `PathResult` |
| `project clone` | `project::clone` | `sysand.project.clone` | `client.project().clone` | `ProjectCloneResult` |
| `project source add` | `project::source::add` | `sysand.project.source.add` | `client.project().source().add` | `MutationResult` |
| `project source remove` | `project::source::remove` | `sysand.project.source.remove` | `client.project().source().remove` | `MutationResult` |
| `project source list` | `project::source::list` | `sysand.project.source.list` | `client.project().source().list` | `ListFieldResult<SourceEntry>` |
| `project info name get` | `project::info::name::get` | `sysand.project.info.name.get` | `client.project().info().name().get` | `ScalarFieldResult<String>` |
| `project info name set` | `project::info::name::set` | `sysand.project.info.name.set` | `client.project().info().name().set` | `ScalarFieldResult<String>` |
| `project info description get` | `project::info::description::get` | `sysand.project.info.description.get` | `client.project().info().description().get` | `ScalarFieldResult<Option<String>>` |
| `project info description set` | `project::info::description::set` | `sysand.project.info.description.set` | `client.project().info().description().set` | `ScalarFieldResult<Option<String>>` |
| `project info description clear` | `project::info::description::clear` | `sysand.project.info.description.clear` | `client.project().info().description().clear` | `MutationResult` |
| `project info version get` | `project::info::version::get` | `sysand.project.info.version.get` | `client.project().info().version().get` | `ScalarFieldResult<String>` |
| `project info version set` | `project::info::version::set` | `sysand.project.info.version.set` | `client.project().info().version().set` | `ScalarFieldResult<String>` |
| `project info license get` | `project::info::license::get` | `sysand.project.info.license.get` | `client.project().info().license().get` | `ScalarFieldResult<Option<String>>` |
| `project info license set` | `project::info::license::set` | `sysand.project.info.license.set` | `client.project().info().license().set` | `ScalarFieldResult<Option<String>>` |
| `project info license clear` | `project::info::license::clear` | `sysand.project.info.license.clear` | `client.project().info().license().clear` | `MutationResult` |
| `project info website get` | `project::info::website::get` | `sysand.project.info.website.get` | `client.project().info().website().get` | `ScalarFieldResult<Option<String>>` |
| `project info website set` | `project::info::website::set` | `sysand.project.info.website.set` | `client.project().info().website().set` | `ScalarFieldResult<Option<String>>` |
| `project info website clear` | `project::info::website::clear` | `sysand.project.info.website.clear` | `client.project().info().website().clear` | `MutationResult` |
| `project info maintainer list` | `project::info::maintainer::list` | `sysand.project.info.maintainer.list` | `client.project().info().maintainer().list` | `ListFieldResult<String>` |
| `project info maintainer set` | `project::info::maintainer::set` | `sysand.project.info.maintainer.set` | `client.project().info().maintainer().set` | `ListFieldResult<String>` |
| `project info maintainer add` | `project::info::maintainer::add` | `sysand.project.info.maintainer.add` | `client.project().info().maintainer().add` | `MutationResult` |
| `project info maintainer remove` | `project::info::maintainer::remove` | `sysand.project.info.maintainer.remove` | `client.project().info().maintainer().remove` | `MutationResult` |
| `project info maintainer clear` | `project::info::maintainer::clear` | `sysand.project.info.maintainer.clear` | `client.project().info().maintainer().clear` | `MutationResult` |
| `project info topic list` | `project::info::topic::list` | `sysand.project.info.topic.list` | `client.project().info().topic().list` | `ListFieldResult<String>` |
| `project info topic set` | `project::info::topic::set` | `sysand.project.info.topic.set` | `client.project().info().topic().set` | `ListFieldResult<String>` |
| `project info topic add` | `project::info::topic::add` | `sysand.project.info.topic.add` | `client.project().info().topic().add` | `MutationResult` |
| `project info topic remove` | `project::info::topic::remove` | `sysand.project.info.topic.remove` | `client.project().info().topic().remove` | `MutationResult` |
| `project info topic clear` | `project::info::topic::clear` | `sysand.project.info.topic.clear` | `client.project().info().topic().clear` | `MutationResult` |
| `project metadata created get` | `project::metadata::created::get` | `sysand.project.metadata.created.get` | `client.project().metadata().created().get` | `ScalarFieldResult<DateTime<Utc>>` |
| `project metadata index list` | `project::metadata::index::list` | `sysand.project.metadata.index.list` | `client.project().metadata().index().list` | `ListFieldResult<IndexEntry>` |
| `project metadata checksum list` | `project::metadata::checksum::list` | `sysand.project.metadata.checksum.list` | `client.project().metadata().checksum().list` | `ListFieldResult<ChecksumEntry>` |
| `project metadata metamodel get` | `project::metadata::metamodel::get` | `sysand.project.metadata.metamodel.get` | `client.project().metadata().metamodel().get` | `ScalarFieldResult<Option<MetamodelRef>>` |
| `project metadata metamodel set-standard` | `project::metadata::metamodel::set_standard` | `sysand.project.metadata.metamodel.set_standard` | `client.project().metadata().metamodel().setStandard` | `ScalarFieldResult<Option<MetamodelRef>>` |
| `project metadata metamodel set-custom` | `project::metadata::metamodel::set_custom` | `sysand.project.metadata.metamodel.set_custom` | `client.project().metadata().metamodel().setCustom` | `ScalarFieldResult<Option<MetamodelRef>>` |
| `project metadata metamodel clear` | `project::metadata::metamodel::clear` | `sysand.project.metadata.metamodel.clear` | `client.project().metadata().metamodel().clear` | `MutationResult` |
| `project metadata includes-derived get` | `project::metadata::includes_derived::get` | `sysand.project.metadata.includes_derived.get` | `client.project().metadata().includesDerived().get` | `ScalarFieldResult<Option<bool>>` |
| `project metadata includes-derived set` | `project::metadata::includes_derived::set` | `sysand.project.metadata.includes_derived.set` | `client.project().metadata().includesDerived().set` | `ScalarFieldResult<Option<bool>>` |
| `project metadata includes-derived clear` | `project::metadata::includes_derived::clear` | `sysand.project.metadata.includes_derived.clear` | `client.project().metadata().includesDerived().clear` | `MutationResult` |
| `project metadata includes-implied get` | `project::metadata::includes_implied::get` | `sysand.project.metadata.includes_implied.get` | `client.project().metadata().includesImplied().get` | `ScalarFieldResult<Option<bool>>` |
| `project metadata includes-implied set` | `project::metadata::includes_implied::set` | `sysand.project.metadata.includes_implied.set` | `client.project().metadata().includesImplied().set` | `ScalarFieldResult<Option<bool>>` |
| `project metadata includes-implied clear` | `project::metadata::includes_implied::clear` | `sysand.project.metadata.includes_implied.clear` | `client.project().metadata().includesImplied().clear` | `MutationResult` |
| `dependency add` | `dependency::add` | `sysand.dependency.add` | `client.dependency().add` | `MutationResult` |
| `dependency remove` | `dependency::remove` | `sysand.dependency.remove` | `client.dependency().remove` | `MutationResult` |
| `dependency list` | `dependency::list` | `sysand.dependency.list` | `client.dependency().list` | `ListFieldResult<UsageEntry>` |
| `lock update` | `lock::update` | `sysand.lock.update` | `client.lock().update` | `LockUpdateResult` |
| `env create` | `env::create` | `sysand.env.create` | `client.env().create` | `EnvCreateResult` |
| `env sync` | `env::sync` | `sysand.env.sync` | `client.env().sync` | `EnvSyncResult` |
| `env install` | `env::install` | `sysand.env.install` | `client.env().install` | `EnvInstallResult` |
| `env uninstall` | `env::uninstall` | `sysand.env.uninstall` | `client.env().uninstall` | `MutationResult` |
| `env list` | `env::list` | `sysand.env.list` | `client.env().list` | `EnvironmentListResult` |
| `env source list` | `env::source::list` | `sysand.env.source.list` | `client.env().source().list` | `ListFieldResult<SourceEntry>` |
| `build project` | `build::project` | `sysand.build.project` | `client.build().project` | `BuildArtifactResult` |
| `build workspace` | `build::workspace` | `sysand.build.workspace` | `client.build().workspace` | `BuildArtifactsResult` |
| `resolve show` | `resolve::show` | `sysand.resolve.show` | `client.resolve().show` | `ResolveMatchesResult` |

## Decision Summary

- Overloaded `info` behavior is split into `project.*` and `resolve.show` command families.
- Flag-verb forms are replaced by explicit path verbs (`set`, `add`, `clear`, `list`).
- Side-effect controls are explicit enums (`UpdateMode`, `DependencyMode`).
- Shared option groups (`ResolveOptions`, `SourceSpec`) are reused unchanged across projections.

## Remaining Risks

1. Migration cost from existing top-level commands and aliases can be high without a staged deprecation matrix.
2. If future commands reintroduce mixed local/remote semantics, the one-shape rule could regress.
3. Generator design is out of scope here; manual drift risk remains until schema extraction is implemented.

## Recommended Next Steps After Sign-Off

1. Freeze this operation catalog as `v1alpha` and add compatibility tests against it.
2. Implement Rust operation modules and typed error codes first.
3. Rebuild CLI parser as a thin adapter over the new Rust operations.
4. Regenerate Python and Java wrappers from a single operation definition table.
5. Add golden tests that assert each CLI command maps to one Rust operation ID.
6. Add cross-language parity tests for representative commands in each namespace.
