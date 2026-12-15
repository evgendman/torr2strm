# Architecture

## Source of truth and processing path

TorrServer is the sole source of truth for torrent membership, info hash, category and mutable metadata. Every run reads current membership and mutable fields through action=list. FileStats are selected in this order: valid nested or top-level data already present in the current action=list response, the local infohash-keyed source cache, the optional read-only arr2torr SQLite table, then the existing action=get/metadata-load fallback. The arr2torr database supplies only immutable FileStats; it cannot establish membership or override current TorrServer metadata. The separate source cache stores only file IDs, relative paths, lengths and original order—not title, category, IDs or custom metadata. New/uncached torrents retain the action=get and metadata-load fallback. The synchronizer then reuses cached NFO streamdetails where available and reconciles independent Jellyfin and Kodi/Elementum projections. After a successful full pass it records an inventory/config signature. A later run may skip quality resolution and output planning only if that signature still matches and every manifest-owned STRM, NFO (including shared tvshow.nfo content hashes), directory and permission validates without symlinked managed paths; any drift falls back to normal reconciliation and self-repair.

## arr2torr pending ownership — Phase 27

When a listed hash has no valid FileStats in the current action=list item or local source cache, torr2strm performs an indexed SELECT 1 FROM pending_adds WHERE hash = ? in the configured arr2torr database. The lookup is by the hash primary key and uses the existing SQLite read-only connection. No status predicate is applied: any row, including failed, is an ownership marker. The pending lookup and the subsequent torrent_file_stats lookup share one read transaction so arr2torr's atomic FileStats-write/pending-delete transition cannot be observed halfway through.

A pending hash is retained in each existing output manifest and does not trigger torr2strm's action=get, playlist, metadata activation or polling. It does not consume torr2strm's own FileStats attempts and is not recorded as an independent terminal marker. failed remains deferred until arr2torr explicitly retries it; once arr2torr confirms FileStats and removes the pending row, the next run reads the shared FileStats record. A hash absent from pending_adds continues through the normal TorrServer fallback so manual additions remain supported.

The set of pending hashes is included in the projection signature. When pending hashes are the only deferred inventory members, their existing output records are included in per-output integrity checks, allowing a stable pending-only inventory to use FAST_PATH without deleting outputs or forcing full reconciliation on every timer run. The state is recomputed from SQLite on every run; no pending marker is persisted in torr2strm's source cache.

## Missing FileStats admission and retry state

The full TorrServer action=list inventory is fetched on every run. FileStats availability is checked in source-priority order before a torrent can enter the per-run acquisition cap:

1. Valid FileStats already present in the current action=list response, including nested and top-level forms.
2. A complete, validated local source_cache.json entry keyed by infohash.
3. When configured, a complete, validated row from arr2torr's read-only SQLite torrent_file_stats table.
4. Only when all configured sources miss or return invalid data does the torrent enter the bounded TorrServer acquisition queue.

A local cache hit or arr2torr SQLite hit is processed without a count limit. A successful arr2torr hit is immediately normalized into a TorrentSnapshot and written through the existing local source-cache v1 format. It therefore becomes a local cache hit on the next run. arr2torr supplies immutable FileStats only; title, category, provider IDs, quality/custom metadata and magnet are refreshed from the current TorrServer list item.

The default sync.max_torrents_missing_filestats_per_run is 75; zero disables the cap. Eligible torrents are selected in current TorrServer action=list order. Successful TorrServer acquisitions are cached and leave the missing queue on the next run. An unsuccessful completed acquisition remains at the front and is retried in the next run; after the third failure it becomes terminal and no longer consumes a slot. Items deferred only by the cap retain managed Jellyfin/Kodi output and do not increment the verification-attempt counter.

A missing SQLite row is a normal miss. A database access/busy/WAL error or invalid row is logged and falls back to TorrServer; SQLite errors do not themselves consume a per-torrent FileStats verification attempt. The arr2torr reader uses SQLite read-only URI mode and PRAGMA query_only=ON; it never creates or migrates the database.

A successful full TorrServer inventory remains authoritative for disappearance cleanup. Skipped/terminal items still present in action=list are never mistaken for removed torrents. arr2torr database membership is never used to reintroduce a torrent that is absent from the current TorrServer inventory.

## Category, quality, identity and display labels

Category comes only from TorrServer's top-level category field. Supported movie/tv values are used; a blank or unsupported category remains _uncategorized. No title-based inference, provider lookup, or enrichment can change it.

Usable video dimensions already embedded in TorrServer metadata have priority:
- A maximum video dimension of at least 3840 pixels selects `4K`.
- Usable lower dimensions select `1080p`, even if the title contains a 4K marker.
- If usable dimensions are missing or invalid, a recognized structured quality/resolution value describing the release selects the root.
- If structured resolution is unavailable, a clear standalone `4K` or `2160p` token in the TorrServer release title may select `4K`; an explicit marker in a file path is the next fallback.
- Without higher-priority evidence, the root defaults to `1080p`.

Recognized structured quality/resolution fields that describe the release are the second source of quality-root evidence, after usable video dimensions embedded in TorrServer metadata and before title/path markers. Cached NFOs preserve exact-file streamdetails only; they cannot determine category, root, or display label. The service never calls JacRed, Prowlarr, other external sources, TorrServer `/ffp/`, or local ffprobe.

Display-label priority:
1. ffprobe JSON already included in TorrServer metadata.
2. Structured quality/resolution fields already present in TorrServer metadata.
3. Explicit quality markers in the TorrServer release title.
4. Unknown (omit the quality suffix).

Explicit labels are normalized (for example, 480p, 720p, 1080p, 1080i, 1440p, 2160p, 2160p HDR, 2160p DV). Source/codec tokens such as WEB-DL, BluRay, HEVC, or HD do not establish resolution by themselves. Unknown label means no quality suffix in the basename, not a claim that the media is 1080p.

Trusted IDs for Kodi grouping must already exist in TorrServer metadata. Unknown IDs, season numbers, and episode numbers are never invented; title similarity never merges unknown identities.

## Jellyfin output

Jellyfin's current per-torrent directory-building/grouping behavior is the compatibility contract and is not redesigned for the Kodi project. Jellyfin continues to create file-level STRM entries with TorrServer /play/{hash}/{file_id} links. Its paths and reverse-delete behavior must be covered by regression tests.

Jellyfin is the only authoritative/read-write output. A tracked Jellyfin STRM deletion may remove a source torrent only when reverse deletion is explicitly enabled, through action=rem. action=drop is forbidden.

## Kodi/Elementum output

Kodi has an independently planned path tree:

- Identified series: tv/<quality-root>/<Series Name> (<Year if known>)/Season NN/.
- Identified movies: movie/<quality-root>/<Movie Name> (<Year if known>)/.
- Unknown TV identity: tv/<quality-root>/<release title>/<original torrent file hierarchy>/.
- Unknown movie/other identity: a torrent-release-title directory, preserving available source layout where individual file items are materialized.

A known series directory has no torrent hash. If genuinely different series IDs collide on the same readable name/year, append the namespaced provider ID only to resolve that collision. Distinct fallback torrents get a short-hash directory suffix only if their title would otherwise collide.

Every Kodi item release remains physically distinct. Its basename includes a readable title/episode coordinate where known, then — <quality-label> if known, then [<short torrent hash>] immediately before the extension. Start with 8 hash characters and lengthen only when short-hash strings collide. If two files in one torrent map to the same logical episode, append a file ordinal only to those colliding items.

Kodi directory and filename components, including torrent-internal folders for unidentified content, are sanitized for Windows/SMB: forbidden characters are replaced, reserved device names are prefixed, and trailing dots/spaces are removed. `.strm` and `.nfo` extensions stay intact. This is Kodi-only; Jellyfin's Linux path naming is unchanged. The next normal sync reconciles old managed paths with the sanitized paths recorded in the manifest; do not rename managed files manually.

Playback semantics do not change:

- Movies: one torrent-level Elementum STRM per release, no oindex.
- TV: one STRM per playable file with oindex equal to that source file's original zero-based FileStats order.
- Kodi output is read-only and never removes a TorrServer torrent.

## Manifest and shared-folder reconciliation

Each output has its own root marker and manifest. The manifest is the source of truth mapping each STRM/NFO to full torrent hash, source file path/id/order, and output-relative paths. Kodi's shared `tvshow.nfo` is referenced separately by each release record using that series root, so it is removed only after the last reference disappears. Filenames and short hashes are display aids, never deletion identities.

Kodi series/season directories may be shared by several torrents. The synchronizer reconciles each torrent's entries independently; it removes only old managed files no longer referenced by any new record and prunes directories only when empty. Removing one torrent cannot delete another release's STRM or a still-used tvshow.nfo. Source torrents disappearing from TorrServer are reflected in all enabled outputs on the next sync. The independent source cache is pruned only after a successful complete inventory confirms disappearance; listed-but-deferred torrents retain their cache entries.

## NFO contract

No human-readable display title/name fields are written to any NFO. This is intentional: Kodi was observed to replace its scraper-localized title with NFO title values after scraping; Jellyfin should obtain localized names by provider ID.

- Kodi movie NFO: trusted IDs, streamdetails already available for the represented movie, and a Combination NFO URL when a trustworthy TMDb ID is available.
- Kodi TV: one `tvshow.nfo` at the root of each identified series directory per quality root, with trusted series IDs and a Combination NFO URL when a trustworthy TMDb ID is available. Streamdetails may be copied from the deterministic representative release only when already available.
- Kodi TV does not create NFO sidecars beside episodes or in season folders; the internet scraper is responsible for per-episode metadata. Unknown series identities do not receive a speculative `tvshow.nfo`.
- Jellyfin's existing per-item NFO generation is unchanged. No new ffprobe calls are made; missing technical details do not prevent STRM generation.

NFO format is v3. It is distinct from software/manifest versions; the Kodi TV sidecar-policy change does not alter the serialized format of the NFOs that remain. Current development trees are cleaned and rebuilt; no physical directory-tree migration is performed. If an older NFO is encountered through manifest-based cache reuse, title-like fields are removed during format upgrade.

## Rebuild and safety

For v1.4.0, stop the service and timer, disable Jellyfin reverse deletion while clearing state, empty only the configured Jellyfin and Kodi output roots (including their `.torr2strm` manifests and root markers), then run a fresh sync. Do not remove arbitrary parent directories. `action=drop` is never used. The independent `hotcached` project is out of scope.
