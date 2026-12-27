# About this fork

A fork of [yackey-labs/diesel-libsql](https://github.com/yackey-labs/diesel-libsql). It carries changes that upstream has not merged yet, and is meant to go away once upstream has them.

## Branches

| Branch | Content |
|---|---|
| `main` | The same commits as upstream `main`. It only changes by syncing with upstream |
| `develop` | `main` plus the changes below. It only changes through pull requests |

Pull requests to upstream start from `main`, so they hold one change each and nothing else from this fork.

## Tags

Releases of this fork are git tags on `develop`, named `vX.Y.Z-fork.N`. They are not published on crates.io.

- `X.Y.Z` follows semantic versioning for users of the fork. Before 1.0, a breaking change raises `Y`.
- `N` counts the releases with the same `X.Y.Z`.
- Upstream tags have no `-fork.N`. The version in `Cargo.toml` stays the upstream one.

```toml
diesel-libsql = { git = "https://github.com/yasuomaidana/diesel-libsql", tag = "vX.Y.Z-fork.N" }
```

## Changes this fork carries

| Change | Upstream |
|---|---|
| SQLite insert semantics (no `DEFAULT` keyword, batch inserts) and the `chrono` feature | [#5](https://github.com/yackey-labs/diesel-libsql/pull/5), open |
| `cte-ext` feature: recursive queries with `diesel-cte-ext` | [#6](https://github.com/yackey-labs/diesel-libsql/pull/6), open |
| Diesel 2.4 and diesel-async 0.10 | [#7](https://github.com/yackey-labs/diesel-libsql/pull/7), open |
| `diesel-cte-ext` 0.4.0, pinned to a commit until it is on crates.io | Fork only |
| libsql 0.10, opentelemetry 0.33 and updated lock file | Not proposed yet |
| CI on `develop`, and this file | Fork only |

When upstream merges a change, sync `main`, merge it into `develop`, and remove the row. When the table holds only fork-only rows, move back to the upstream crate.
