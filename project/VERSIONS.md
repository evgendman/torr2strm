# Version model

Current stable software release target: **1.4.20** (Phase 24, production-accepted; publication is automated by PR #27 merge). The optional arr2torr SQLite FileStats integration is installed and exercised on reference MINI-Ubuntu. It keeps manifest v5, NFO v3 and source-cache v1 unchanged.

- Previous official tag/release: https://github.com/evgendman/torr2strm/releases/tag/v1.4.19 (published 2026-12-11).
- v1.4.20 implementation PR: https://github.com/evgendman/torr2strm/pull/27.
- GitHub PR CI and local validation: compilation and all 83 tests passed. Stable v1.4.20 tag/release is created by the main-branch release workflow after PR merge.
- Reference MINI-Ubuntu: v1.4.20 installed and accepted in production stress testing on 2026-12-14; timer enabled/active.

## Independent version domains

| Version domain | Current value | Meaning |
|---|---:|---|
| Application | 1.4.20 production-accepted / pending automated publication | The installed and reviewed candidate is 1.4.20; the main-branch merge triggers the stable tag/release workflow. |
| Manifest schema | v5 | On-disk Jellyfin/Kodi synchronization manifest |
| NFO format | v3 | Format of generated NFO content |
| Source cache | v1 | Separate FileStats inventory and per-hash verification cache |

These version domains are intentionally independent. Increment the manifest schema or NFO format only when their respective serialized formats change. Source-cache v1 remains compatible with v1.4.19; its optional filestats_verification field stores completed FileStats-acquisition attempt state. The obsolete filestats_cursor field used by v1.4.18 is removed when an existing cache is loaded; the FileStats records and verification state are retained.

## v1.4.19 implementation (previous stable)

v1.4.19 selects at most 75 entries from the current TorrServer action=list order, but only when valid FileStats are absent from both that list item and the local cache. Cache hits and valid list-embedded FileStats are processed without a count limit. A successfully acquired FileStats inventory is cached and naturally leaves the queue on the next run. Failed completed verification windows are retried on the next run; the third completed per-hash failure becomes terminal. Service-wide network/API failures do not consume per-hash attempts. The persistent queue cursor is no longer used.

## v1.4.20 implementation

v1.4.20 adds an optional read-only reader for arr2torr's immutable `torrent_file_stats` records. Source priority remains current TorrServer list FileStats, local source cache, arr2torr SQLite, and only then TorrServer detail activation. The SQLite record is validated for schema, hash, checksum, IDs, paths, lengths and original order. Mutable metadata and current membership remain authoritative in TorrServer. A successful SQLite hit warms the existing local source cache.

Production acceptance on 2026-12-14 confirmed a real SQLite hit with no `action=get`, `/playlist` or polling requests; the next unchanged-inventory run used local cache/FAST_PATH without any further SQLite detail lookups. Source-cache v1, manifest v5 and NFO v3 remain unchanged.

## Deployment and publication

The reference-host production configuration explicitly sets max_torrents_missing_filestats_per_run = 75. Three production runs on 2026-12-11 succeeded: one controlled launch and two timer-triggered runs. All 225 selected FileStats acquisitions succeeded; the timer is enabled and active. Detailed counts and elapsed times are recorded in project/CURRENT_STATE.md.

Stable releases are published by the main-branch workflow after a reviewed merge that changes RELEASE_VERSION. The workflow validates all software-version sources, compiles/tests, creates the release archive and SHA256SUMS, and creates the matching GitHub tag/release. See docs/releasing.md.
