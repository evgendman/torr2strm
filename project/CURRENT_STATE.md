# Current state

## Development candidate

Target version: **v1.4.20** (not released or deployed).

- Branch: feature/arr2torr-filestats-sqlite-v1.4.20, based on current main commit bb9a94c.
- Phase 24 adds optional, read-only reuse of arr2torr torrent_file_stats.
- Initial implementation and integration tests are present; all 83 tests pass locally on Python 3.14.4. GitHub Actions CI on Python 3.13 passed for draft PR #27 (compile and test jobs).
- Draft PR: https://github.com/evgendman/torr2strm/pull/27; commit aa29a3fa5f123f01b0514811b113993312caedfc. Not merged.
- Read-only live preflight passed on 2026-12-14 against /var/lib/torr-arr-importer/state.db: query_only=1, 94 rows, schema version 1; SHA-256 and sample FileStats validation passed. One eligible live TorrServer item produced a candidate TorrentSnapshot from SQLite with zero action=get and /playlist calls. The selected sample contained one file; multi-file source-order preservation is additionally covered by the three-file automated regression. Full log: /tmp/torr2strm-v1.4.20/arr2torr-preflight.log.
- Production remains on v1.4.19; torr2strm.timer is enabled/active and torr2strm.service is inactive after successful prior runs. No production config, executable, output tree, manifest, source cache, TorrServer inventory, arr2torr database, or timer state was changed by this candidate/preflight.


## Stable release

Current stable version: **v1.4.19**.

- GitHub Release: https://github.com/evgendman/torr2strm/releases/tag/v1.4.19
- Tag: v1.4.19
- Tagged/main release commit: 65966aea60c6633824ed0d5635fd1b1d09a15e1e
- Published: 2026-12-11
- Pull-request CI, main-branch CI and the release workflow: passed.
- Official assets: torr2strm-v1.4.19.tar.gz and SHA256SUMS.
- Local reference-host verification: Python compilation and all 75 tests passed before installation.

The release removes the persistent FileStats cursor, selects missing-FileStats entries in the current TorrServer action=list order, explicitly sets the missing-FileStats batch cap to 75, preserves source-cache v1 and its per-hash verification data, and covers the warning/warning/critical Apprise dispatch sequence in regression tests.

## Reference deployment — MINI-Ubuntu

v1.4.19 is installed at /opt/torr2strm/torr2strm.py. The installed version check returned 1.4.19. The production config explicitly sets max_torrents_missing_filestats_per_run = 75 and notifications are enabled with the existing warnings/critical tags.

Systemd timer: enabled and active.
Systemd service: oneshot; inactive/dead after successful runs.
Timer schedule: OnBootSec=2min, OnUnitActiveSec=5min, RandomizedDelaySec=15s, AccuracySec=1s.
Manifest schema: v5. NFO format: v3. Source cache: v1.

### Production run acceptance on 2026-12-11

All three production synchronizations completed successfully. Each fetched 75 out of the selected missing-FileStats queue, and all 75 selected items reached METADATA_READY. No FILESTATS_RETRY_WAIT, TORRENT_DEFERRED, or terminal FileStats verification events were recorded.

| Run | Start → finish (+05) | Application elapsed | Missing before batch | Selected | Deferred by cap | Quality ready / unresolved | Created STRM | Created NFO | Unchanged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Controlled production run | 11:42:22 → 11:45:21 | 179.05s | 838 | 75 | 763 | 2901 / 768 | 150 | 150 | 5652 |
| Timer run 1 | 11:57:19 → 12:00:53 | 213.60s | 688 | 75 | 613 | 3051 / 618 | 150 | 150 | 5952 |
| Timer run 2 | 12:02:27 → 12:05:41 | 193.83s | 613 | 75 | 538 | 3126 / 543 | 150 | 150 | 6102 |

The created counts above are combined across Jellyfin and Kodi/Elementum: 75 STRM and 75 NFO per output. Each run updated both output manifests and the source cache. After the second timer run the source cache contained 3131 torrent records.

The unresolved/failed summary is not a FileStats acquisition-failure count. In these runs it comprises entries deferred only by the per-run batch cap plus five deterministic QUALITY_SKIP records for TorrServer items with no playable video files. The same five no-video entries were reported in all three runs. No source-torrent reverse deletion was reported.

The timer interval was confirmed to re-arm after each oneshot run. The two observed periodic start times were five minutes and eight seconds apart; both finished before the next timer trigger. The next trigger after the second run was scheduled for 12:07:42 (+05).

## Preserved state and compatibility

- No clean rebuild, output-root deletion, manifest migration or NFO schema migration is required for v1.4.19.
- Both output roots and manifests remain in place. The normal runs created new STRM/NFO files and updated the manifests.
- The source cache remains v1. The obsolete v1.4.18 filestats_cursor field is removed when v1.4.19 loads the cache; cached FileStats and per-hash verification data are retained.
- Manifest v5 and NFO v3 are independent from the software version and were not incremented.
- The installer preserves an existing production config. It restores the timer's enabled/disabled state but does not start the service or timer; first sync and timer enablement are deliberate operator steps.
- Current code does not query JacRed, Prowlarr or other external metadata sources and does not request TorrServer /ffp/ or run local ffprobe.

## Remaining scope

Phase 10 — a separate backward-compatible orchestration/check/report interface for torr2jellyfin — remains explicitly deferred and is not a dependency of standalone torr2strm.

The production runs did not encounter per-torrent FileStats failures or a terminal third failure. The first two completed-failure warning routes and third-failure critical route are covered by the Apprise dispatch regression test using a mocked HTTP endpoint; no live failure notification was deliberately generated during acceptance.

For release preparation and automatic publication, see docs/releasing.md. For the implementation and completed/deferred phases, see ROADMAP.md.
