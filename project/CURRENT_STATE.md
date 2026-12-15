# Current state

## Unreleased candidate — v1.4.23

- Branch: feature/phase27-arr2torr-pending-v1.4.23, based on stable main/tag fd2bb939b76ca36f963dc86809ade573d5527367 (v1.4.22).
- Implements Phase 27: use arr2torr's indexed pending_adds.hash as the processing-ownership gate when current list/local FileStats sources miss. Any row status, including failed, defers torr2strm's own TorrServer detail activation.
- The pending lookup and torrent_file_stats lookup share one read-only SQLite read transaction. No status filtering, full-table scan, arr2torr schema migration, write or new state file is introduced.
- Pending hashes preserve existing output-manifest records, do not consume local FileStats attempts, and do not generate permanent torr2strm terminal markers. They are represented in the projection signature so a stable pending-only inventory can re-enter FAST_PATH.
- A successful arr2torr transition atomically writes FileStats and removes the pending row; the next torr2strm run consumes the shared record. Hashes without pending rows keep the existing TorrServer fallback.
- Local validation on MINI-Ubuntu, Python 3.14.4: compilation passed and all 112 tests passed. GitHub PR CI, stable publication and production deployment are pending.
- Production remains on v1.4.22 until this candidate passes publication, archive verification and controlled rollout.

## Current stable release and production acceptance

Current stable version: v1.4.22, published on 2026-12-14 through the documented GitHub Actions workflow.

- Branch PR: https://github.com/evgendman/torr2strm/pull/28.
- Merge/tag commit: fd2bb939b76ca36f963dc86809ade573d5527367.
- Official release: https://github.com/evgendman/torr2strm/releases/tag/v1.4.22; archive and SHA256SUMS are attached.
- Combines Phase 25's persistent exact-infohash no-video terminal decisions and Phase 26's managed-output stat fingerprints.
- Source-cache v1, manifest v5 and NFO v3 remain unchanged.
- Reference MINI-Ubuntu is running v1.4.22 at /opt/torr2strm/torr2strm.py; its five-minute timer is enabled and active.

## Previous stable release — v1.4.20 (historical acceptance)

v1.4.20 was published on 2026-12-14 through the documented GitHub Actions workflow and is superseded by v1.4.22.

- Branch: `feature/arr2torr-filestats-sqlite-v1.4.20`, based on main commit `bb9a94c`.
- Merged PR: https://github.com/evgendman/torr2strm/pull/27.
- Merge/tag commit: `c403c1c99b625c2edeea6f91947010ecc92e55bd`.
- Phase 24 adds optional, read-only reuse of arr2torr `torrent_file_stats`; the installed source at `/opt/torr2strm/torr2strm.py` matches the PR branch blob exactly.
- The production configuration contains `[arr2torr].database_path = "/var/lib/torr-arr-importer/state.db"`. The reader uses SQLite read-only mode and `PRAGMA query_only=ON`; arr2torr code, schema, timer and DB contents were not changed.
- GitHub Actions CI on Python 3.13 and local Python 3.14 compilation passed; all 83 tests passed.
- Read-only live preflight on 2026-12-14 validated the actual shared database (94 rows, schema v1, checksum/sample validation) and materialized a live current-inventory TorrentSnapshot from SQLite with zero TorrServer detail calls.
- The live stress test exercised newly added Radarr-1080 hashes and subsequent alternate releases. Successful acquisitions were read from arr2torr SQLite and then warmed into the torr2strm source cache. Problematic/unavailable releases remained independent of the successful-hash cache path.
- Representative productive run (2026-12-14 15:13 +05): inventory 4489; source requests `list=1,get=0,playlist=0,polls=0`; `cache_hits=4457,cache_misses=1`; `arr2torr_db_hits=1`, DB misses/invalid/errors all zero; two STRM files created across Jellyfin and Kodi. The new hash was the only source-cache miss and was resolved from SQLite.
- Next unchanged-inventory run (15:17 +05): `FAST_PATH=true`, elapsed 19.53s, `get=0,playlist=0,polls=0`, 4458 cache hits, zero cache misses, and zero arr2torr DB hits/misses/invalid/errors.
- The timer remained enabled/active. Existing output trees, manifests, FileStats source cache and TorrServer inventory were preserved; no clean rebuild or schema migration was performed.

## Historical stable publication — v1.4.20

- GitHub Release: https://github.com/evgendman/torr2strm/releases/tag/v1.4.20
- Tag: `v1.4.20`
- Tag/main commit: `c403c1c99b625c2edeea6f91947010ecc92e55bd`
- Published: 2026-12-14
- Main-branch CI and release workflow: passed.
- Assets: `torr2strm-v1.4.20.tar.gz` and `SHA256SUMS`; both are attached to the GitHub Release.
- PR #27 was merged; the tag was created by the automatic release workflow, not manually.

## Previous stable release — v1.4.19

Superseded by v1.4.20; retained as historical release record.

- GitHub Release: https://github.com/evgendman/torr2strm/releases/tag/v1.4.19
- Tag: v1.4.19
- Tagged/main release commit: 65966aea60c6633824ed0d5635fd1b1d09a15e1e
- Published: 2026-12-11
- Pull-request CI, main-branch CI and the release workflow: passed.
- Official assets: torr2strm-v1.4.19.tar.gz and SHA256SUMS.
- Local reference-host verification: Python compilation and all 75 tests passed before installation.

The release removes the persistent FileStats cursor, selects missing-FileStats entries in the current TorrServer action=list order, explicitly sets the missing-FileStats batch cap to 75, preserves source-cache v1 and its per-hash verification data, and covers the warning/warning/critical Apprise dispatch sequence in regression tests.

## Reference deployment — MINI-Ubuntu

v1.4.22 is currently installed at /opt/torr2strm/torr2strm.py. The production config retains max_torrents_missing_filestats_per_run = 75 and adds the optional read-only arr2torr database path. Notifications remain enabled with the existing warnings/critical tags.

Systemd timer: enabled and active.
Systemd service: oneshot; inactive/dead after successful runs.
Timer schedule: OnBootSec=2min, OnUnitActiveSec=5min, RandomizedDelaySec=15s, AccuracySec=1s.
Manifest schema: v5. NFO format: v3. Source cache: v1.

### Historical v1.4.19 production acceptance on 2026-12-11

All three production synchronizations completed successfully. Each fetched 75 out of the selected missing-FileStats queue, and all 75 selected items reached METADATA_READY. No FILESTATS_RETRY_WAIT, TORRENT_DEFERRED, or terminal FileStats verification events were recorded.

| Run | Start → finish (+05) | Application elapsed | Missing before batch | Selected | Deferred by cap | Quality ready / unresolved | Created STRM | Created NFO | Unchanged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Controlled production run | 11:42:22 → 11:45:21 | 179.05s | 838 | 75 | 763 | 2901 / 768 | 150 | 150 | 5652 |
| Timer run 1 | 11:57:19 → 12:00:53 | 213.60s | 688 | 75 | 613 | 3051 / 618 | 150 | 150 | 5952 |
| Timer run 2 | 12:02:27 → 12:05:41 | 193.83s | 613 | 75 | 538 | 3126 / 543 | 150 | 150 | 6102 |

The created counts above are combined across Jellyfin and Kodi/Elementum: 75 STRM and 75 NFO per output. Each run updated both output manifests and the source cache. After the second timer run the source cache contained 3131 torrent records.

The unresolved/failed summary is not a FileStats acquisition-failure count. In these runs it comprises entries deferred only by the per-run batch cap plus five deterministic QUALITY_SKIP records for TorrServer items with no playable video files. The same five no-video entries were reported in all three runs. No source-torrent reverse deletion was reported.

The timer interval was confirmed to re-arm after each oneshot run. The two observed periodic start times were five minutes and eight seconds apart; both finished before the next timer trigger. The next trigger after the second run was scheduled for 12:07:42 (+05).

### v1.4.20 production stress-test acceptance — 2026-12-14

- The test used the live production inventory and the normal five-minute timers; no isolated DB, test output tree, or substitute TorrServer was introduced.
- New Radarr-1080 hashes were added in waves. Several FileStats imports completed and were observed downstream; other releases timed out while TorrServer attempted to retrieve their metainfo. Those unavailable releases were not counted as failures of the SQLite reuse path.
- In the 15:13:03 +05 run, the current inventory contained 4489 torrents. The new SQLite-backed item was resolved without TorrServer detail retrieval: `list=1,get=0,playlist=0,polls=0`, `arr2torr_db_hits=1`, DB misses/invalid/errors zero, `cache_hits=4457`, `cache_misses=1`. Two STRM outputs were created (one per output tree).
- The subsequent 15:17:31 +05 run entered `FAST_PATH=true` in 19.53s. It had 4458 local-cache hits, zero cache misses, zero `get`/`playlist`/polls and zero arr2torr DB accesses/errors.
- These results support the intended behavior: the first successful FileStats path is reused from SQLite, then from the local cache; unchanged inventories do not reopen detail requests. They do not measure a controlled before/after percentage reduction in CPU utilization.
- Stress-test releases that could not obtain metainfo from TorrServer remain an availability issue outside this acceptance criterion. Their pending state does not invalidate the cache/anti-reactivation result.

## Preserved state and compatibility

- No clean rebuild, output-root deletion, manifest migration or NFO schema migration was required for v1.4.20 or v1.4.22.
- Both output roots and manifests remain in place. The normal runs created new STRM/NFO files and updated the manifests.
- The source cache remains v1. The obsolete v1.4.18 filestats_cursor field remains removed; cached FileStats, per-hash acquisition verification data and the new read-only arr2torr integration are retained.
- Manifest v5 and NFO v3 are independent from the software version and were not incremented.
- The installer preserves an existing production config. It restores the timer's enabled/disabled state but does not start the service or timer; first sync and timer enablement are deliberate operator steps.
- Current code does not query JacRed, Prowlarr or other external metadata sources and does not request TorrServer /ffp/ or run local ffprobe.

## Remaining scope

Phase 10 — a separate backward-compatible orchestration/check/report interface for torr2jellyfin — remains explicitly deferred and is not a dependency of standalone torr2strm.

The production runs did not encounter per-torrent FileStats failures or a terminal third failure. The first two completed-failure warning routes and third-failure critical route are covered by the Apprise dispatch regression test using a mocked HTTP endpoint; no live failure notification was deliberately generated during acceptance.

For release preparation and automatic publication, see docs/releasing.md. For the implementation and completed/deferred phases, see ROADMAP.md.
