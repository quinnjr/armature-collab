# Changelog — `armature-collab`

All notable changes to this crate will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this crate adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Earlier changes are recorded in the workspace [`CHANGELOG.md`](../CHANGELOG.md).

## [Unreleased]

## [0.8.0] - 2026-12-04

### Changed

- **Breaking:** replaced `chrono` with `time` 0.3 (`chrono` is unmaintained, RUSTSEC-2026-0543). Every public timestamp is now a `time::OffsetDateTime` (always UTC) instead of `chrono::DateTime<chrono::Utc>`:
  - `UserPresence::last_seen`, `PresenceSnapshot::timestamp`
  - `SessionState::last_activity`, `SessionInfo::created_at`, `SessionInfo::last_activity`
  - `ClientConnection::connected_at`, `ClientConnection::last_message`
  - `PendingOp::received_at`
  - `SyncStats::last_sync` (`Option<DateTime<Utc>>` → `Option<OffsetDateTime>`)

  The serde wire format is unchanged: timestamps (including `Document`'s private `created_at`/`updated_at`) are still written byte-for-byte as chrono wrote them (RFC 3339, UTC, `Z`, 0/3/6/9 fractional digits), and JSON produced by earlier versions, or any RFC 3339 value, still deserialises. Users only need to switch code that reads or builds these fields from `chrono` to `time` (e.g. `Utc::now()` → `OffsetDateTime::now_utc()`). `PresenceManager::cleanup_stale` and `SessionManager::cleanup_idle` now treat an age too large to represent as "nothing is stale" instead of falling back to one hour (presence) or wrapping (sessions).
- Raised the MSRV to Rust 1.100 (`rust-version = "1.100"`); the CI MSRV job now checks on 1.100.0.

### Removed

- Dropped unused dependencies: `armature-core`, `armature-log`, `armature-websocket`, `async-trait`, `bytes`, `ropey`.
- **Breaking:** removed the no-op feature `websocket` (also dropped from `full`).

## [0.7.0] - 2026-10-29

### Changed

- Requires `armature-core` 0.12 (was `0.11`).

## [0.6.0] - 2026-10-17

### Changed

- **Sibling requirements follow the security-hardening release train (breaking).**
  `armature-core` 0.10 → 0.11, `armature-log` 0.2 → 0.3, `armature-websocket` 0.4 → 0.5. Those releases change public APIs and secure-by-default behaviour
  (see each crate's CHANGELOG); this crate's minor moves with them so a
  downstream build can't mix it with the previous sibling releases. No code
  changes in this crate.

## [0.5.0] - 2026-09-15

### Changed

- **Breaking:** requires `armature-core` 0.10 (was `0.9`); its types appear in this crate's API, so the requirement change is breaking here and the minor moves. Part of the `armature-core` 0.10 release train.
- **Breaking:** requires `armature-websocket` 0.4 (was `0.3`); its types appear in this crate's API, so the requirement change is breaking here and the minor moves. Part of the `armature-core` 0.10 release train.
- Dependencies bumped to their latest releases: `tokio` 1.52 → 1.53, `uuid` 1.23 → 1.26.

## [0.4.0] - 2026-08-05

### Changed

- **Requires `armature-core` 0.9 (breaking).** The requirement moved `0.8` →
  `0.9`. `armature-core 0.9.0` itself moves `armature-h1` across a breaking
  0.x boundary; because `armature-core` types appear in this crate's own
  public API, the requirement change is breaking here too and the minor moves
  with it. Under Cargo's 0.x caret rules the 0.8 and 0.9 types are distinct
  and do not unify, so a consumer holding an `armature-core 0.8` type cannot
  pass it to this crate. Part of the `armature-core 0.9.0` release train; see
  `armature-core`'s CHANGELOG for the publish order.

## [0.3.1] - 2026-08-04

### Fixed

- Requirements on sibling armature crates name a minor instead of `0`. Under
  Cargo's 0.x rules `version = "0"` matches any release ever made, and edition
  2024 selects the MSRV-aware resolver, so a consumer declaring an older
  `rust-version` was handed the oldest version satisfying it — resolving
  `armature-core = "0"` on Rust 1.89 produced `armature-core 0.2.3` while an
  explicit `armature-core = "0.8"` elsewhere in the same graph pulled 0.8.2.
  Two copies of core, and a build failing on symbols the older one lacks. Each
  0.x minor in this family is a breaking change, so the requirement now names
  one. No API change.
