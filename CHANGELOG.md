# Changelog — `armature-toon`

All notable changes to this crate will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this crate adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Earlier changes are recorded in the workspace [`CHANGELOG.md`](../CHANGELOG.md).

## [Unreleased]

## [0.9.0] - 2026-12-29

### Changed

- **Breaking:** moves to `serde_toon` 0.3 (was 0.2), which writes TOON v4.1. The serialized text changes: arrays read `tags[2]: a,b` instead of `tags: [2]: a,b`, struct fields keep their declaration order instead of being sorted, and NaN and infinity become `null`. Text written by earlier versions still parses.

### Deprecated

- `ToonSerializer::with_type_hints` and `include_type_hints` have no effect. They added a `#` length marker, which TOON v2 and later forbid.

## [0.8.0] - 2026-12-04

### Changed

- Requires `armature-core` 0.14.
- Raised the MSRV to Rust 1.100 (`rust-version = "1.100"`); the CI MSRV job now checks on 1.100.0.

### Removed

- Dropped the unused dependency `armature-log`.

## [0.7.0] - 2026-10-29

### Changed

- Requires `armature-core` 0.12 (was `0.11`).

## [0.6.0] - 2026-10-17

### Changed

- **Sibling requirements follow the security-hardening release train (breaking).**
  `armature-core` 0.10 → 0.11, `armature-log` 0.2 → 0.3. Those releases change public APIs and secure-by-default behaviour
  (see each crate's CHANGELOG); this crate's minor moves with them so a
  downstream build can't mix it with the previous sibling releases. No code
  changes in this crate.

## [0.5.0] - 2026-09-15

### Changed

- **Breaking:** requires `armature-core` 0.10 (was `0.9`); its types appear in this crate's API, so the requirement change is breaking here and the minor moves. Part of the `armature-core` 0.10 release train.

