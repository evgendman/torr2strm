# Version model

Current stable software release: **1.4.20**, published on 2026-12-14. Phase 24's optional arr2torr SQLite FileStats integration is installed and production-accepted on reference MINI-Ubuntu. It keeps manifest v5, NFO v3 and source-cache v1 unchanged.

- Official tag/release: https://github.com/evgendman/torr2strm/releases/tag/v1.4.20.
- Tag target: `c403c1c99b625c2edeea6f91947010ecc92e55bd`; published 2026-12-14.
- PR #27, main-branch CI and release workflow: merged/passed. Archive and SHA256SUMS are attached.
- Previous release: v1.4.19, published 2026-12-11.
- Reference MINI-Ubuntu: v1.4.20 installed and accepted in production stress testing on 2026-12-14; timer enabled/active.

## Unreleased candidate — v1.4.22

Branch: feature/phase25-26-v1.4.22, based on main commit 70d251f87cf3c430047fc94645db838e3bb42a07. The candidate combines Phase 25 and Phase 26; the earlier Phase 25 v1.4.21 target is superseded by this combined delivery. It is not published or installed. Local Python 3.14.4 compilation and all 105 tests pass; GitHub PR #28 CI passed on 2026-12-14 using Python 3.13; reference-host acceptance is pending.

Phase 25 adds an optional quality_terminal_skips map to source-cache v1. The record is scoped to full infohash, complete FileStats fingerprint, normalized video-extension policy and classifier revision. Matching records bypass repeated no-video classification; failed/incomplete FileStats never establish a marker. Output cleanup must be confirmed before marker persistence.

Phase 26 adds optional managed_output_fingerprints state to source-cache v1. A stat-only hit requires matching output root, filesystem type, path, role, expected content digest, device, inode, file mode/type, size, mtime_ns and ctime_ns. Only known local filesystems are eligible. Missing, corrupt, changed or unsupported state falls back to full content verification. Shared series-level tvshow.nfo remains on the original full-read path.

## Independent version domains

| Version domain | Current value | Meaning |
|---|---:|---|
| Application | 1.4.20 stable | Published stable release, installed and production-accepted on reference MINI-Ubuntu. |
| Manifest schema | v5 | On-disk Jellyfin/Kodi synchronization manifest |
| NFO format | v3 | Format of generated NFO content |
| Source cache | v1 | FileStats inventory, per-hash verification, optional terminal-skip and managed-output fingerprint state |

These version domains are intentionally independent. Increment the manifest schema or NFO format only when their respective serialized formats change. Source-cache v1 remains compatible with v1.4.19; its optional filestats_verification field stores completed FileStats-acquisition attempt state. The obsolete filestats_cursor field used by v1.4.18 is removed when an existing cache is loaded; the FileStats records and verification state are retained.

## v1.4.19 implementation (previous stable)

v1.4.19 selects at most 75 entries from the current TorrServer action=list order, but only when valid FileStats are absent from both that list item and the local cache. Cache hits and valid list-embedded FileStats are processed without a count limit. A successfully acquired FileStats inventory is cached and naturally leaves the queue on the next run. Failed completed verification windows are retried on the next run; the third completed per-hash failure becomes terminal. Service-wide network/API failures do not consume per-hash attempts. The persistent queue cursor is no longer used.

## v1.4.20 implementation

v1.4.20 adds an optional read-only reader for arr2torr's immutable `torrent_file_stats` records. Source priority remains current TorrServer list FileStats, local source cache, arr2torr SQLite, and only then TorrServer detail activation. The SQLite record is validated for schema, hash, checksum, IDs, paths, lengths and original order. Mutable metadata and current membership remain authoritative in TorrServer. A successful SQLite hit warms the existing local source cache.

Production acceptance on 2026-12-14 confirmed a real SQLite hit with no `action=get`, `/playlist` or polling requests; the next unchanged-inventory run used local cache/FAST_PATH without any further SQLite detail lookups. Source-cache v1, manifest v5 and NFO v3 remain unchanged.

## Deployment and publication

The reference-host production configuration explicitly sets max_torrents_missing_filestats_per_run = 75. Three production runs on 2026-12-11 succeeded: one controlled launch and two timer-triggered runs. All 225 selected FileStats acquisitions succeeded; the timer is enabled and active. Detailed counts and elapsed times are recorded in project/CURRENT_STATE.md.

Stable releases are published by the main-branch workflow after a reviewed merge that changes RELEASE_VERSION. The workflow validates all software-version sources, compiles/tests, creates the release archive and SHA256SUMS, and creates the matching GitHub tag/release. See docs/releasing.md.
