# Synchronization workflow

Each systemd service invocation is a complete, bounded synchronization pass. TorrServer remains the only source of torrent membership, category and mutable metadata. The current implementation does not search JacRed or Prowlarr, request TorrServer `/ffp/`, or run local ffprobe.

## 1. Load configuration and current inventory

1. Load and validate the TOML configuration.
2. Fetch the complete TorrServer `action=list` inventory. A successful full list is authoritative for membership and confirmed source disappearance.
3. Load the private source cache at `/var/lib/torr2strm/source_cache.json`. The cache stores complete validated FileStats inventories by full infohash, plus the per-hash FileStats verification state. It does not store authoritative titles, categories or mutable custom metadata.
4. If a v1.4.18 cache still contains `filestats_cursor`, v1.4.19 removes that obsolete field during cache loading. Cache version 1, cached FileStats and verification state are retained.

## 2. Determine which torrents consume the batch limit

For every current list item, check for a complete usable FileStats inventory in this order:

1. FileStats embedded in the current `action=list` item.
2. A validated full FileStats inventory in the local source cache.
3. Otherwise, classify the hash as missing FileStats.

All torrents covered by steps 1 or 2 are processed without a count limit. Only the missing-FileStats queue consumes `[sync].max_torrents_missing_filestats_per_run`. The default is `75`; `0` means unlimited. Eligible items are selected in the order returned by the current TorrServer `action=list` response. No hash sorting or persistent queue cursor is used.

A successful FileStats acquisition is written to the source cache, so that hash naturally leaves the missing queue on the next run. Items deferred only by the cap retain their existing managed output and do not consume a verification attempt.

## 3. Acquire missing FileStats with bounded verification

For a selected missing hash, the service uses TorrServer `action=get`, requests metadata loading through `/playlist` when needed, and polls `action=get` within the configured metadata window.

- A completed unsuccessful per-torrent verification window increments that hash's attempt count once, regardless of the number of polls.
- The first two completed failures remain eligible for retry on the next run.
- The third completed failure becomes terminal and no longer consumes a batch slot.
- A service-wide network, authentication, rate-limit or API failure is not evidence that a specific torrent is defective and does not consume its attempt.
- If valid FileStats later appear in the current list or cache, retry/terminal state is cleared.
- A listed-but-deferred or terminal hash is not treated as a disappeared source. Retry state is pruned only after a successful complete inventory confirms the hash is absent.

## 4. Resolve snapshots and materialize outputs

The current TorrServer list remains the source for mutable title, category, provider IDs and custom data. Category is never inferred from title or external metadata; blank or unsupported values map to `_uncategorized` according to the category contract.

Quality-root evidence is evaluated in this order:

1. Usable video dimensions already embedded in TorrServer metadata.
2. A recognized structured quality/resolution value describing the release.
3. An explicit `4K`/`2160p` marker in the torrent title.
4. The same explicit marker in file paths.
5. The `1080p` default.

Root classification remains separate from the optional displayed quality label. Cached NFOs may supply exact-file streamdetails, but they do not determine category, quality root or display label. No new ffprobe request is made.

The service creates independent Jellyfin and Kodi/Elementum projections, writes STRM/NFO files, and updates the respective manifests. Jellyfin remains the authoritative/read-write output and may reverse-delete a torrent only when explicitly configured, using `action=rem`. Kodi is read-only. Source torrents that disappear from TorrServer are reflected in both outputs after a successful complete inventory.

A dry run performs discovery and planning but does not mutate managed output files, directories or manifests and does not remove source torrents. It may still update source-cache metadata when applying the legacy cursor removal.

## 5. Persist cache, report and notify

After a normal run, persist the validated FileStats cache and verification state. The whole-inventory projection signature is set only when the pass has definitive outcomes and all outputs succeed. A later run may take `FAST_PATH` only when the signature matches and every manifest-owned managed object, directory and permission passes integrity checks; otherwise, normal reconciliation repairs drift.

The final `DONE` record reports inventory, quality resolution, created/updated/unchanged/failed counts, cache and TorrServer request counters, and elapsed time. Per-torrent recoverable errors do not fail the whole oneshot. Fatal configuration or source-inventory errors may exit non-zero.

Warnings and failures captured during the run are dispatched through Apprise according to the configured tags. Warning events use the warning route; terminal/critical events use the critical route. Notification delivery failures are logged and do not fail an otherwise completed synchronization.
