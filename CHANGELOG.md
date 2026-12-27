## Unreleased

### Breaking changes

- require Diesel 2.4 and diesel-async 0.10; `AsyncConnection::transaction` now takes an async closure (`async |conn| { .. }`) instead of `scope_boxed`
- require libsql 0.10 and, for the `otel` feature, opentelemetry 0.33

### Features

- accept libsqlite3-sys up to 0.40
- use diesel-cte-ext 0.4 for the `cte-ext` feature

### Notes

- Diesel 2.4's batch update (one `UPDATE` for many rows) is not supported on the `LibSql` backend

## 0.1.4 (2026-04-04)

### Fixes

- enable INSERT DEFAULT keyword support in SqlDialect

## 0.1.3 (2026-04-04)

### Fixes

- handle ExecuteReturnedRows, align OTel with semconv v1.34

## 0.1.2 (2026-04-04)

### Features

- bump opentelemetry to 0.31, widen libsqlite3-sys range

## 0.1.1 (2026-04-04)

### Fixes

- broken doc links, exclude encryption from CI (needs cmake)
- exclude server tests from CI (require local turso dev)
- use crates-io-auth-action for OIDC trusted publishing
