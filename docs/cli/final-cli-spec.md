# Final Sysand CLI Spec

Date: 2026-03-12
Status: Proposed final for implementation planning

## Design Contract

This CLI follows the authoritative rework rules:

- resources are nouns, actions are verbs
- command path encodes the operation
- one command shape implies one operation and one return shape
- Rust operation model is canonical; CLI is a projection
- side effects are explicit, not hidden behind negative booleans

## Grammar

Canonical grammar:

```text
sysand [GLOBAL_OPTIONS] <namespace> [<resource> ...] <verb> [OPERANDS...] [OPTIONS...]
```

Rules:

- `<namespace>` and `<resource>` tokens are nouns (`project`, `metadata`, `source`, `env`).
- final token in the path is the action verb (`get`, `set`, `add`, `remove`, `list`, `show`, `update`, `sync`).
- required data is positional operands.
- optional behavior is expressed as options.
- no operation meaning is encoded through mutually exclusive verb-like flags.

## Global Options

- `--config <FILE>`: explicit config file
- `--no-config`: disable config discovery
- `--log-level <error|warn|info|debug|trace>`
- `--format <text|json>`: rendering only; does not change operation result type

## Shared Option Semantics

These names are stable across all commands:

- `--project <PATH>`: project root path
- `--workspace <PATH>`: workspace root path
- `--env <PATH>`: environment directory path
- `--target <PATH>`: output target path
- `--index <URL>`: extra index URL (repeatable)
- `--default-index <URL>`: default index URL (repeatable)
- `--index-mode <default|none>`: whether index lookup is used
- `--include-std`: include stdlib entries in resolve/source operations
- `--dependency-mode <all|none>`: include dependency processing or not
- `--update <manifest|lock|sync>`: side-effect depth after dependency mutation
- `--source-kind <auto-path|auto-url|editable|local-src|local-kpar|remote-src|remote-kpar|remote-git>`
- `--source <VALUE>`: concrete source value paired with `--source-kind`

## Full Command Tree

```text
sysand
  project
    init <PROJECT_PATH>
    show [--project <PATH>]
    root [--project <PATH>]
    clone <LOCATOR> [--target <PATH>] [--version <VERSION>] [--dependency-mode <all|none>] [resolve options]

    source add <PATH>... [--project <PATH>] [--checksum <none|sha256>] [--index-symbols <on|off>] [--language <auto|sysml|kerml>]
    source remove <PATH>... [--project <PATH>]
    source list [--project <PATH>] [--dependency-mode <all|none>] [--env <PATH>] [--include-std]

    info name get [--project <PATH>]
    info name set <NAME> [--project <PATH>]

    info description get [--project <PATH>]
    info description set <DESCRIPTION> [--project <PATH>]
    info description clear [--project <PATH>]

    info version get [--project <PATH>]
    info version set <VERSION> [--project <PATH>] [--allow-non-semver]

    info license get [--project <PATH>]
    info license set <SPDX_EXPR> [--project <PATH>] [--allow-non-spdx]
    info license clear [--project <PATH>]

    info website get [--project <PATH>]
    info website set <URI> [--project <PATH>]
    info website clear [--project <PATH>]

    info maintainer list [--project <PATH>]
    info maintainer set <VALUE>... [--project <PATH>]
    info maintainer add <VALUE> [--project <PATH>]
    info maintainer remove <INDEX> [--project <PATH>]
    info maintainer clear [--project <PATH>]

    info topic list [--project <PATH>]
    info topic set <VALUE>... [--project <PATH>]
    info topic add <VALUE> [--project <PATH>]
    info topic remove <INDEX> [--project <PATH>]
    info topic clear [--project <PATH>]

    metadata created get [--project <PATH>]
    metadata index list [--project <PATH>]
    metadata checksum list [--project <PATH>]

    metadata metamodel get [--project <PATH>]
    metadata metamodel set-standard <sysml|kerml> [--release <YYYYMMDD>] [--project <PATH>]
    metadata metamodel set-custom <IRI> [--project <PATH>]
    metadata metamodel clear [--project <PATH>]

    metadata includes-derived get [--project <PATH>]
    metadata includes-derived set <true|false> [--project <PATH>]
    metadata includes-derived clear [--project <PATH>]

    metadata includes-implied get [--project <PATH>]
    metadata includes-implied set <true|false> [--project <PATH>]
    metadata includes-implied clear [--project <PATH>]

  dependency
    add <IRI> [<VERSION_REQ>] [--project <PATH>] [--source-kind <KIND> --source <VALUE>] [--update <manifest|lock|sync>] [resolve options]
    remove <IRI> [--project <PATH>]
    list [--project <PATH>]

  lock
    update [--project <PATH>] [resolve options]

  env
    create [--env <PATH>]
    sync [--project <PATH>] [--env <PATH>] [resolve options]
    install <IRI> [<VERSION_REQ>] [--env <PATH>] [--source-kind <KIND> --source <VALUE>] [--allow-overwrite] [--allow-multiple] [--dependency-mode <all|none>] [resolve options]
    uninstall <IRI> [<VERSION_REQ>] [--env <PATH>]
    list [--env <PATH>]
    source list <IRI> [<VERSION_REQ>] [--env <PATH>] [--dependency-mode <all|none>] [--include-std]

  build
    project [--project <PATH>] [--target <PATH>]
    workspace [--workspace <PATH>] [--target <PATH>]

  resolve
    show <IRI_OR_URL> [--relative-root <PATH>] [resolve options]
```

## Command Return-Shape Intent

CLI rendering may be text or JSON, but operation result contracts are stable:

- mutation commands return `MutationResult` (what changed, warnings)
- single-resource query commands return a single typed object
- list commands return typed arrays
- build commands return artifact path object(s)
- resolve query returns a list of resolved project snapshots

Representative shape mapping:

| Family | Result contract |
| --- | --- |
| `project show` | `ProjectSnapshot` |
| `project info <scalar> get` | `ScalarFieldResult<T>` |
| `project info <list> list` | `ListFieldResult<String>` |
| `project source list` | `SourceListResult` |
| `dependency list` | `ListFieldResult<UsageEntry>` |
| `dependency add/remove` | `MutationResult` |
| `lock update` | `LockUpdateResult` |
| `env list` | `EnvironmentListResult` |
| `env source list` | `SourceListResult` |
| `build project/workspace` | `BuildArtifactResult` or `BuildArtifactsResult` |
| `resolve show` | `ResolveMatchesResult` |

## Naming Rules

- use singular namespace nouns (`project`, not `projects`)
- use imperative verbs (`add`, `remove`, `show`, `set`, `clear`)
- avoid aliases that hide operation meaning
- avoid negatives for main behavior switches
- use 0-based indexes for list removal commands

## Explicit CLI Ambiguities Remaining

1. `project source list` ordering and dedup policy across transitive dependencies needs implementation-level finalization.
2. `build workspace` default artifact naming policy for duplicate project names across different folders needs final tie-breaker rule.
3. `resolve show` merge order between `--default-index` and `--index` is specified as deterministic but exact precedence output diagnostics need final wording.
