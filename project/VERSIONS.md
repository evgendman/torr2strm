# Version model

Current stable software release: **1.4.19**.

Development candidate: **1.4.20**, implementing Phase 24 (optional arr2torr SQLite FileStats reuse). It is not published or installed. The planned integration keeps manifest v5, NFO v3 and source-cache v1 unchanged.

- Official tag/release: https://github.com/evgendman/torr2strm/releases/tag/v1.4.19
- Tag target: 65966aea60c6633824ed0d5635fd1b1d09a15e1e
- Published: 2026-12-11
- GitHub PR CI, main CI and release workflow: passed.
- Reference MINI-Ubuntu: v1.4.19 installed; production sync and two timer-triggered cycles completed successfully; timer enabled/active.

## Independent version domains

| Version domain | Current value | Meaning |
|---|---:|---|
| Application | 1.4.19 stable / 1.4.20 development | Candidate branch version markers identify the development candidate; main remains 1.4.19 until reviewed merge. |
| Manifest schema | v5 | On-disk Jellyfin/Kodi synchronization manifest |
| NFO format | v3 | Format of generated NFO content |
| Source cache | v1 | Separate FileStats inventory and per-hash verification cache |

These version domains are intentionally independent. Increment the manifest schema or NFO format only when their respective serialized formats change. Source-cache v1 remains compatible with v1.4.19; its optional filestats_verification field stores completed FileStats-acquisition attempt state. The obsolete filestats_cursor field used by v1.4.18 is removed when an existing cache is loaded; the FileStats records and verification state are retained.

## v1.4.19 implementation

v1.4.19 selects at most 75 entries from the current TorrServer action=list order, but only when valid FileStats are absent from both that list item and the local cache. Cache hits and valid list-embedded FileStats are processed without a count limit. A successfully acquired FileStats inventory is cached and naturally leaves the queue on the next run. Failed completed verification windows are retried on the next run; the third completed per-hash failure becomes terminal. Service-wide network/API failures do not consume per-hash attempts. The persistent queue cursor is no longer used.

## Deployment and publication

The reference-host production configuration explicitly sets max_torrents_missing_filestats_per_run = 75. Three production runs on 2026-12-11 succeeded: one controlled launch and two timer-triggered runs. All 225 selected FileStats acquisitions succeeded; the timer is enabled and active. Detailed counts and elapsed times are recorded in project/CURRENT_STATE.md.

Future stable releases are published by the main-branch workflow after a reviewed merge that changes RELEASE_VERSION. The workflow validates all software-version sources, compiles/tests, creates the release archive and SHA256SUMS, and creates the matching GitHub tag/release. See docs/releasing.md.
