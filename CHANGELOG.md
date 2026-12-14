# Changelog
## [Unreleased]

## [0.10.0] - 2026-12-14
### Removed
- The run lockfile: concurrent `work.js` invocations are no longer serialized with a `<identity>.lock` file, and the `RNGIT_LOCK_TIMEOUT_MS` / `RNGIT_LOCK_STALE_MS` env vars are gone. The races the lock guarded against are handled directly now: identity writes were already atomic (temp file + rename), the skill's storage adapter is identity-only so there is no shared RNS cache state, and concurrent first-use key generation converges — each run re-reads the identity after saving and adopts whichever key won the rename race, so parallel runs always use a single identity

## [0.9.0] - 2026-12-07
### Fixed
- Connect timeouts against nodes enforcing RNS 1.6.2 stamps, in three ways:
  - Updated `@reticulum/core` and `@reticulum/node` from 0.10.0 to 0.11.0, aligning the client with the RNS 1.6.2 enforcement rollout: `ALWAYS_STAMP_LINK_REQUESTS` is now on (a link request is stamped even when the destination announced no explicit cost — unstamped requests are rejected by enforcing responders, which previously surfaced as a silent link-establishment timeout), and stamp validation/enforcement defaults match upstream
  - The default link-stamp mining budget is 600 s (was 300 s): the reference rngit server config suggests `link_cost = 18.0` ≈ 2^18 key trials per link request, and the mining time is exponentially distributed, so the budget must cover the tail on slow devices (phones, single-board computers), not the mean. Still tunable via `RNGIT_LINK_STAMP_TIMEOUT_MS`
  - When link-stamp mining fails or times out (`Link.STAMP_FAILURE`), the error now names the announced cost, the implied work and both remedies (raise `RNGIT_LINK_STAMP_TIMEOUT_MS`, or have the node admin lower the rngit server's `link_cost`) instead of surfacing the raw internal error

## [0.8.1] - 2026-12-05
### Fixed
- Link establishment no longer fails with `Link.STAMP_FAILURE` against nodes requiring stamped link requests (RNS 1.6): the link-stamp mining budget is now 300 s instead of @reticulum/core's 15 s default, configurable via `RNGIT_LINK_STAMP_TIMEOUT_MS`
- `WorkClient` now installs `@reticulum/node`'s fast `node:crypto` stamp engine (instead of the WebCrypto default) so stamped path requests and announces mine quickly, and releases the stamp worker on `close()`

## [0.8.0] - 2026-11-24
### Changed
- Updated `@reticulum/core` and `@reticulum/node` from 0.9.3 to 0.10.0, bringing RNS 1.6.x parity: announce/path-request/link-request stamp emission and validation defaults to on, link MTU discovery lets JS-initiated links upgrade above 500 bytes, and several peer-input hardening fixes (announce stamp enforcement bypass, RTT and hashmap bounds validation) land with it
- No client code changes were needed: the transport recall API, identity, link and interface surfaces we depend on are unchanged

## [0.7.0] - 2026-10-04
### Fixed
- Parallel `work.js` runs no longer race each other into failures: CLI invocations are serialized with a lock file next to the identity key, and identity writes are now atomic (temp file + rename)
### Added
- `RNGIT_LOCK_TIMEOUT_MS` / `RNGIT_LOCK_STALE_MS` env vars to tune the run lock (wait budget and stale-lock breaking)
- SKILL.md now instructs agents to run `work.js` commands sequentially, never in parallel

## [0.6.3] - 2026-10-03
### Changed
- Updated `@reticulum/core` and `@reticulum/node` from 0.9.0 to 0.9.3
- `WorkClient.connect()` now awaits `Reticulum.ready()` before loading the
  identity, avoiding persistor-hydration races at startup
- Replaced the hand-rolled path-request/poll loop for learning the remote
  identity with `transport.recallOrSolicitIdentity()`

## [0.6.2] - 2026-09-22
### Fixed
- Migrated identity recall to the reticulum-js 0.9.0 API
  (`rns.transport.recallIdentity`). The `Destination.recall` static removed in
  `@reticulum/core` 0.9.0 made every `connect()` fail with a `TypeError`, so no
  work-document operations could be sent at all
### Added
- Test coverage for the identity-recall path, including a contract guard that
  fails if a future `@reticulum/core` bump removes `transport.recallIdentity`

## [0.6.1] - 2026-09-21

## [0.6.0] - 2026-09-20
### Changed
- Updated `@reticulum/core` and `@reticulum/node` from 0.6.0 to 0.8.2
## [0.5.0] - 2026-08-18
### Removed
- Removed fallback to TCP client interface. Now we only use shared instance and AutoInterface, except if RNS_HOST and RNS_PORT env vars are set
## [0.4.0] - 2026-07-23
### Added
- Now using Reticulum AutoInterface by default
### Changed
- Migrated from the `reticulum-js` package to the split `@reticulum/core` and
  `@reticulum/node` packages
## [0.3.0] - 2026-07-18
### Changed
- Updated to reticulum-js 0.3.0
## [0.2.0] - 2026-07-18
### Added
- Enabled using shared Reticulum interface for the client
## [0.1.0] - 2026-07-18
### Added
- Initial version
