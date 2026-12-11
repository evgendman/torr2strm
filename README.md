# torr2strm v1.4.19

> **Withdrawal notice — 2026-12-10:** the published stable v1.4.17 release is superseded and must not be installed. Its `[sync].max_torrents_per_run` setting caps the entire TorrServer inventory. v1.4.18 replaced that behavior with a limit only for torrents missing valid FileStats in both the current `action=list` item and the local cache. v1.4.19 retains that rule, removes the persistent cursor, and selects eligible items in `action=list` order.


TorrServer -> multiple materialized STRM/NFO trees.

Development plan: [ROADMAP.md](ROADMAP.md).  
Release preparation and automated publication: [docs/releasing.md](docs/releasing.md).

**Release status:** `v1.4.19` is the current stable release. The official [GitHub Release](https://github.com/evgendman/torr2strm/releases/tag/v1.4.19) and `v1.4.19` tag were published on 2026-12-11 at commit `65966aea60c6633824ed0d5635fd1b1d09a15e1e`. The release workflow passed source/version validation, compilation, all 75 tests, archive creation and checksum publication. It is installed on reference MINI-Ubuntu; the first production sync and two timer-triggered runs completed successfully. The timer is enabled and active. This release removes the persistent FileStats cursor, sets the missing-FileStats batch limit to 75, and verifies Apprise warning/warning/critical delivery for all three failed verification attempts. See [CHANGELOG.md](CHANGELOG.md), [ROADMAP.md](ROADMAP.md), [current deployment state](project/CURRENT_STATE.md), and the [release procedure](docs/releasing.md).

TorrServer is the sole source of truth. The service reads its category, metadata and FileStats, then materializes independent Jellyfin and Kodi/Elementum output trees. A persistent cache stores only immutable FileStats inventory; mutable title/category/custom metadata continue to come from the current TorrServer list. All torrents with valid FileStats in the current list or local cache are processed without a count limit. `[sync].max_torrents_missing_filestats_per_run` (default 75; `0` disables the cap) applies only to hashes missing valid FileStats from both sources. The service selects the first eligible torrents in current TorrServer `action=list` order. Successfully acquired FileStats are cached and automatically advance the queue; failed torrents are retried in the next run, with terminal exclusion after three completed unsuccessful verification windows. Service-wide network/API errors do not consume attempts. No external metadata provider is queried.

## Output model

Two output trees are supported now:

### Jellyfin output

- `movie`: one `.strm` per playable video file.
- `tv`: one `.strm` per playable video file under `Season NN`.
- Playback URL is TorrServer `/play/{hash}/{file_id}`.
- Filenames remain unchanged unless multiple files map to one destination. Collision participants receive stable short-hash + TorrServer file-ID suffixes; a residual collision escalates to the full hash. The final `.strm` component stays within 255 UTF-8 bytes; episode identities are never guessed.
- This is the authoritative output and the only output allowed to reverse-delete the source torrent.

Default root:

```text
/mnt/torr2strm-media/
├── movie/
│   ├── 1080p/
│   └── 4K/
└── tv/
    ├── 1080p/
    └── 4K/
```

### Kodi/Elementum output

- `movie`: one torrent-level `.strm` per torrent; no `oindex`.
- `tv`: one `.strm` per playable video file, with the original zero-based FileStats order passed as `oindex`.
- Playback URI uses `plugin://plugin.video.elementum/play?uri=<url-encoded-full-magnet>`.
- The Kodi output is read-only: deleting a Kodi STRM never removes the TorrServer source.
- Kodi path components are sanitized for Windows/SMB clients: forbidden punctuation and reserved device names are handled, each component is bounded to 255 UTF-8 bytes, and long components receive stable identity suffixes while `.strm`/`.nfo` extensions and readable names are preserved. Jellyfin's historical path naming is unchanged.

Default root:

```text
/mnt/torr2strm-media-kodi/
├── movie/
│   ├── 1080p/
│   └── 4K/
└── tv/
    ├── 1080p/
    └── 4K/
```

Each output has its own:

```text
.torr2strm/manifest.json
.torr2strm/root.marker
```

Manifest state is never copied between roots.

## Output permissions

`torr2strm` intentionally uses maximally permissive standard Unix mode bits for every managed object it creates in the configured output trees:

- **Files:** `0666` — read and write for owner, group, and other.
- **Directories:** `0777` — read, write, and traverse for owner, group, and other.

This policy applies to the managed Jellyfin and Kodi/Elementum output trees, including generated STRM/NFO files and synchronization state files. It is an explicit project behavior, not a general security recommendation. It does not itself expose these paths over the network or override separate filesystem ACLs or mount restrictions.

The current design sets modes on individual files and directories; inherited permissions through `setgid` or default ACLs are not being introduced. The synchronizer should correct a mode only when it differs from the target mode. Repeating `chmod` when permissions are already correct changes filesystem metadata such as `ctime` and may generate unnecessary Jellyfin watcher events.

## Category and quality roots

Category is taken only from the category field already present in TorrServer. Supported movie and tv values are preserved. Missing, blank, or unsupported values—including anime—go to _uncategorized. Category is never guessed from title, filename, or external lookup.

The two quality roots are `4K` and `1080p`. The evidence order is: (1) usable video dimensions embedded in TorrServer metadata; (2) a recognized structured quality/resolution value describing the release; (3) an unambiguous `4K`/`2160p` marker in the torrent title; (4) the same marker in file paths; (5) default to `1080p`. Higher-priority evidence wins, so embedded non-4K dimensions or an explicit structured 1080p value override conflicting title/path text. Import provenance (including the Sonarr-1080 route), codec and source labels are not quality evidence. Cached NFOs may preserve stream details for an exact source file, but do not determine category, root, or display label.

torr2strm does not call JacRed, Prowlarr, /ffp/, or any other metadata/probing service. It does not run local ffprobe. A 1080p root does not claim every release in it is actually 1080p.

Kodi remains independent from Jellyfin's existing tree. Identified releases share canonical logical folders only when trusted movie/series IDs already exist in TorrServer metadata. Unknown IDs are never fabricated and title similarity never merges torrents.

## Magnet handling for Kodi

TorrServer's standard status may not expose the original magnet link. The service uses a magnet URI already present in the TorrServer torrent's custom data. If none is available, it constructs a BTIH magnet from the TorrServer hash and title. No external lookup is performed. The URI is URL-encoded as Elementum's uri parameter.

For TV, oindex is the zero-based original FileStats order, not the one-based TorrServer /play file ID and not the sorted path order.

## NFO responsibility boundary

NFOs contain only reliable identifiers and technical stream data. They deliberately do not contain human-readable display names: Kodi was observed to replace its localized scraper title with the NFO title after scraping, and Jellyfin should retrieve localized names from provider IDs.

- **Movie sidecar NFO:** trusted provider IDs, stream details only when already available in a matching release ffprobe payload or cached NFO, and a Kodi Combination NFO scraper URL when a trustworthy TMDb ID is available.
- **Series-root `tvshow.nfo`:** trusted series IDs, a Combination NFO scraper URL when a trustworthy TMDb ID is available, and `fileinfo/streamdetails` from a deterministic representative release only when those details were already available. No display title is written.
- **Kodi TV episode sidecars are not generated.** This leaves episode STRMs eligible for Kodi's internet scraper rather than pinning metadata through local `episodedetails` NFOs. A `tvshow.nfo` is generated only in the root of an identified series; no NFO is emitted in season folders.
- **Jellyfin episode NFO behavior is unchanged.** Jellyfin continues to receive its existing per-file NFO output, including season/episode coordinates and technical details when already available.
- **No generated NFO writes** `title`, `originaltitle`, `sorttitle`, `showtitle`, `name`, year/date display metadata, or any other human-facing title field. Kodi movie NFOs continue to use trusted IDs and available streamdetails plus a Combination URL when a trustworthy TMDb ID exists.

Useful video/audio/subtitle stream fields include codec, bitrate, dimensions, aspect ratio, frame rate, scan type, bit depth, HDR type, stereomode, audio language/channels/sampling rate, and subtitle codec/language/title flags when available.

A valid reusable NFO may be copied between output trees for the same source file. No replacement ffprobe call is made when it is missing. Jellyfin may read the stream details but does not necessarily use them as its effective stream information; their retention is still useful to Kodi and other consumers.

### NFO format and clean rebuild

NFO format version 3 remains independent from software and manifest versions. Kodi movie NFOs and series-root `tvshow.nfo` files use the `<torr2strm formatversion="3" />` marker and a Combination NFO URL after the XML root when a trustworthy TMDb ID is known. Kodi TV episode sidecar NFOs are not generated; Jellyfin's existing episode NFOs remain ordinary XML.

The v1.4.7 tree-layout/NFO policy change is deployed with a clean rebuild rather than a directory-tree or manifest migration; no data migration is attempted. Stop the service/timer and clear only the two configured output-root contents (including each `.torr2strm` manifest and root marker) before the first real sync. Keep `/etc/torr2strm/config.toml`; do not clear TorrServer data or any media/cache directories outside the configured output roots.

## Reverse deletion

Source removal direction is one-way and always applies to all enabled outputs:

```text
TorrServer torrent removed
        ↓
next sync
        ↓
reflection removed from Jellyfin + Kodi trees
```

Only Jellyfin is authoritative in the reverse direction:

```text
Jellyfin managed STRM deleted by user
        ↓
if remove_torrent_on_strm_delete = true
        ↓
TorrServer action=rem
        ↓
all output reflections are removed
```

Kodi is read-only and never performs reverse deletion.

`action=drop` is not used or implemented.

## Configuration and command-line options

The production configuration is `/etc/torr2strm/config.toml`; the repository ships `etc/config.toml.example`. The full parameter reference, defaults and examples are in [docs/configuration.md](docs/configuration.md).

Main sections:

- `[torrserver]`: TorrServer base URL and API/metadata timeouts.
- `[outputs.jellyfin]` and `[outputs.kodi]`: output roots, independent manifests and enable flags. Only Jellyfin can enable reverse deletion.
- `[sync]`: the immutable FileStats source-cache path, the per-run cap for torrents missing valid FileStats (default `75`, with `0` meaning unlimited), eligible video extensions, and the fallback season for TV files whose season cannot be inferred.
- Legacy `[quality]` and `[jacred]` tables are ignored as unknown configuration. Current v1.4.19 does not query JacRed, Prowlarr, TorrServer `/ffp/`, or any other external metadata source.
- `[logging]`: log verbosity.

Command-line parameters (there are no external-source override flags):

```text
--config PATH              Use a configuration file other than /etc/torr2strm/config.toml
--dry-run                  Log planned output changes without writing/deleting output files or removing torrents
--version                  Print the installed version and exit
```


Example:

```bash
sudo /usr/bin/python3 /opt/torr2strm/torr2strm.py --config /etc/torr2strm/config.toml --dry-run
```

## Service behavior

The service is a systemd oneshot triggered by `torr2strm.timer`.

Recoverable media-information failures no longer prevent STRMs from being materialized. Quality uses available embedded dimensions first, then the explicit `4K`/`2160p` title fallback only when dimensions are unavailable, and otherwise defaults to `1080p`. When technical details are unavailable, Jellyfin and Kodi movie NFOs may be identity-only; Kodi TV episode sidecars are not created. Fatal configuration/source errors still exit non-zero.

## Upgrade and deployment

Software version: v1.4.19. Manifest format v5; NFO format v3. In addition to the v1.4.15 parser and earlier category/notification fixes, this release parses top-level FileStats from TorrServer `action=list` and stores complete immutable file inventories in a separate cache at `/var/lib/torr2strm/source_cache.json`. Mutable metadata is refreshed from the current list on every run. Cache hits avoid repeated `action=get`, `/playlist`, and metadata polling. An integrity-guarded whole-inventory fast path skips output regeneration only when the source/config signature matches and all managed STRM/NFO files, manifests, directories and permissions validate. Missing or modified outputs force full reconciliation and repair. Explicit unsupported categories still map to _uncategorized; category is never guessed. The target modes remain 0666 for files and 0777 for directories. Manifest v5 and NFO v3 are retained; no clean rebuild or schema migration is required.

On the first run after upgrading, the source cache is populated and existing manifests gain hashes for the actual NFO bytes on disk. Version-only generated-header differences are preserved without rewriting the NFO files. Subsequent unchanged runs can use the fast path.

For an in-place upgrade, preserve `/etc/torr2strm/config.toml`, TorrServer's inventory and both configured output trees. The installer stops the timer and service and preserves the timer's enabled/disabled state, but does not start the timer. Run the installed version check and a `--dry-run` first. Review any `STRM_COLLISION_RESOLVED` / `STRM_COLLISION_HASH_EXTENDED` entries and confirm there is no `STRM_COLLISION_UNRESOLVED` event before the first real synchronization. Re-enable the timer only after accepting the resulting output.

## Recoverable source errors

If a torrent hash is present in a successfully retrieved TorrServer inventory but its metadata or `FileStats` cannot be read, torr2strm marks that hash as deferred, logs a structured warning, and continues synchronizing other torrents. Existing managed files and manifest records for the deferred hash are preserved unchanged and retried on the next scheduled run. A hash is eligible for source-disappearance cleanup only when it is absent from a successfully retrieved inventory. An item with no playable video remains a deterministic skip, not a metadata-deferred item.

## Apprise alerts

Warnings and critical errors are converted into separate user-facing summaries through the shared Apprise API. Warning messages use tag warnings; critical errors use tag critical. The client sends to POST {apprise_url}/notify/{apprise_config_key} with JSON fields title, body, type, and tag, matching the shared arr-stack integration contract. Telegram tokens, chat IDs and topic IDs remain exclusively in the gateway configuration.

The notification renderer groups events by problem type and media/release, uses the torrent title where available, explains consequences and retry behavior, and lists representative files for STRM-name collisions. Several events for the same media and issue are combined into one media entry. Torrent hashes are used as a fallback identity when no reliable title is available; repeated titles are disambiguated with a short hash. Known recoverable source failures such as HTTP 404, connection errors, timeouts, invalid responses, and unavailable metadata have distinct explanations. Successful cleanup operations and intermediate metadata fallbacks are not presented as user-facing failures. Full paths, raw event codes, exception details, and tracebacks remain in the local journal for diagnosis.

Alerts are optional and disabled by default. Set notifications.enabled = true in /etc/torr2strm/config.toml after verifying the gateway address and configuration key. Alert fingerprints are stored separately at /var/lib/torr2strm/notification_state.json; unchanged user-facing summaries are not resent on every five-minute cycle, a clean cycle resets the fingerprint, and failed Apprise delivery is logged locally without failing synchronization. Notification-only changes do not change the media-tree layout, manifest schema, or NFO format.