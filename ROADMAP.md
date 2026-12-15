# torr2strm Development Roadmap

> **v1.4.17 withdrawal notice (2026-12-10):** the stable GitHub Release was published but is withdrawn from recommended deployment; do not install it. Its rotating limit incorrectly capped the entire TorrServer inventory. The corrected v1.4.18 implementation was developed from the v1.4.16 source tag; the v1.4.17 tag/archive are retained for traceability.

> **v1.4.12 was published, installed, and accepted on the reference mini-PC on 2026-10-23.** GitHub Actions passed compilation and 49 regression tests. The controlled mini-PC sync verified the Kodi TV canonical-directory migration for all 10 episodes, preserved every STRM payload, and a second live run reported `created=0 updated=0 unchanged=304 failed=1` with no path, mode, `mtime`, or `ctime` changes across 3,401 inspected filesystem objects. Phases 14–16 are accepted for the tested scenarios. Jellyfin log review for 12:10–12:39 showed periodic Webhook notifier completion roughly every 91 seconds, with no explicit scan/refresh/watcher entries in the filtered lines; the dashboard showed the last full-library scan about four hours earlier (duration about one minute). This is reasonable acceptance evidence, not proof that no incremental refresh occurred. The timer was enabled at 12:52:38 +05 on 2026-10-23. Its immediate catch-up activation completed at 12:53:05 and two normal five-minute periodic activations ran 12:57:39–12:58:05 and 13:02:40–13:03:07. All three exited successfully with `created=0 updated=0 unchanged=304 failed=1`. Jellyfin's filtered log showed only its existing ~91-second Webhook notifier cadence and no explicit scan/refresh/watcher entries around either periodic cycle. No recurrence of the suspected scanning anomaly was observed during these two cycles; this does not prove that no incremental refresh occurred. Phase 10, the separate torr2jellyfin orchestration interface, remains deferred.
> **v1.4.15 was published, installed, and accepted on reference MINI-Ubuntu on 2026-10-29.** GitHub Actions passed compilation and all 59 tests for PR #22. The official release archive checksum and installed-source SHA-256 were verified. A controlled live sync completed with exit status 0 across 635 torrents (`quality_ready=635 quality_unresolved=0 created=0 updated=15 unchanged=1255 failed=0`, 311.28 seconds). Post-sync validation passed for both 635-record manifests, all 33 corrected-season STRMs in each of the Jellyfin and Kodi output trees, and Kodi episode numbering for X-Files S03 (24 episodes) and The Umbrella Academy S03 (10 episodes). The timer was restored and verified active/enabled. The dry-run's Jellyfin-removal logging gap remains a non-blocking follow-up; no second idempotency run is claimed.
> Baseline: prior implementation v1.4.0.
> Scope: STRM/NFO tree generation for Jellyfin and Kodi/Elementum. The separate `hotcached` project is out of scope.

## 1. Goal

Keep Jellyfin's existing output-tree construction, grouping, and NFO behavior intact while maintaining a separate normalized, human-readable Kodi tree. For identified series, Kodi groups releases by stable series identity into one series directory per quality root. Preserve individual releases, Kodi scraper discovery for episodes, independent manifests, and safe synchronization.

## 2. Previous implementation baseline (`v1.4.0`)

### Jellyfin output

- Jellyfin is the authoritative output and the only output that can initiate reverse deletion of a TorrServer torrent.
- It creates file-level STRM entries for playable video files, using TorrServer `/play/{hash}/{file_id}` URLs.
- Its current directory-building/grouping behavior is the compatibility baseline and must not be redesigned as part of Kodi normalization.
- Reverse deletion is opt-in and uses `action=rem` only. `action=drop` is not used.
- Jellyfin and Kodi have independent output roots, root markers, and manifests.

### Kodi/Elementum output

- Kodi output is read-only: removing a Kodi STRM must never remove the source torrent.
- Movies currently use a torrent-level STRM and do not use `oindex`.
- TV output currently creates one STRM per playable file and passes the original zero-based FileStats order as Elementum `oindex`.
- Playback uses an Elementum plugin URI. The tree-layout work must not break this playback contract.

### Shared media information

- TorrServer is the source of truth for torrent inventory, info hash, and FileStats.
- Categories, quality roots, magnets, and IDs use only data already present in TorrServer; no external enrichment is performed.
- torr2strm does not execute local ffprobe and never calls TorrServer `/ffp/{hash}/{file_id}`. It reads ffprobe data already present in TorrServer metadata and may reuse cached NFO streamdetails for NFO output only.
- If technical stream details are not already available for an item, its NFO is identity-only. No new media probe is requested to populate it.
- Quality root has exactly two values, `4K` and `1080p`. The planned evidence order is: (1) usable video dimensions embedded in TorrServer ffprobe metadata; (2) a recognized explicit quality/resolution value in structured TorrServer metadata; (3) an unambiguous `4K`/`2160p` marker in the torrent title or release/file paths; (4) default to `1080p` only when none of those sources establishes 4K. A Sonarr-1080 origin/transfer path is not proof of actual quality and must not override stronger evidence.
- Kodi has been observed to replace scraped display titles with titles from NFO late in its processing. Jellyfin reads ffprobe information present in NFO but does not use it as the effective stream metadata. Therefore the target NFO contract deliberately excludes human-readable name/title fields from both outputs.

## 3. Agreed target invariants

These decisions are settled and should not be reopened during implementation unless a reproducible technical defect makes a change unavoidable.

### 3.1 Output separation

1. **Jellyfin path/grouping behavior remains unchanged.** Its current folder-generation algorithm is not redesigned. It will continue to materialize its existing tree and use its current per-file playback URLs.
2. **Kodi gets its own normalized tree.** Kodi path planning must be independent of Jellyfin path planning, even though discovery and media-information collection may be shared.
3. Each output keeps an independent root, root marker, and manifest. Kodi stays read-only; only an explicitly enabled, tracked Jellyfin STRM deletion can cause TorrServer `action=rem`. Never use `action=drop`.

### 3.2 Quality root and quality label

4. There are exactly two quality roots: `4K` and `1080p`. The `1080p` root contains everything not classified into `4K`; it does not assert that every release within it is actually 1080p.
5. Quality-root classification makes no new ffprobe requests and follows a strict evidence order: (a) usable video dimensions already attached to TorrServer ffprobe metadata; (b) a recognized explicit quality/resolution value in structured TorrServer metadata; (c) an unambiguous `4K`/`2160p` marker in the TorrServer torrent title or release/file paths; (d) `1080p` as the default when no higher-priority evidence establishes 4K. Usable technical dimensions always win: a maximum dimension of at least 3840 selects `4K`, while usable lower dimensions select `1080p`. Structured quality metadata takes precedence over title/path markers. A marker in a title or path must not override usable technical dimensions or a recognized structured quality value. The way a torrent entered TorrServer—including the Sonarr-1080 workflow or a transfer service—is provenance, not quality evidence, and must not by itself force the `1080p` root.
6. The displayed `quality_label` is independent from the root and uses only TorrServer data: embedded ffprobe data, structured quality fields, explicit title markers, then unknown. Cached NFOs may preserve NFO streamdetails but do not provide category, root, or filename labels.
7. Do not manufacture a display quality label. If no TorrServer-provided data supports a label, omit the quality suffix. The root classifier may also use an explicit structured quality value or title/release-path marker under item 5; these root-only fallbacks must not invent unrelated HDR/DV details. If no evidence supports `4K`, the root defaults to `1080p`.
8. Normalize known quality markers to a consistent display label. Examples include `480p`, `720p`, `1080p`, `1080i`, `1440p`, `2160p`, `2160p HDR`, and `2160p DV`. Recognize standalone/unambiguous `4K` and `2160p` markers in the torrent title or release/file paths as root-selection evidence under item 5. Add `HDR` or `DV` to a display label only when supported by already-available technical metadata or an explicit recognized marker. Do not infer resolution from source/codec tokens such as `WEB-DL`, `BluRay`, `HEVC`, or `HD` alone.
9. The root and display label may differ: a title can retain a `1440p` label while using the `1080p` root. A recognized structured quality value or a title/release-path `4K`/`2160p` marker may select the `4K` root only after higher-priority evidence is unavailable; these sources must not override usable non-4K dimensions or conflicting recognized structured quality metadata.
10. Root selection follows item 5's priority exactly: usable ffprobe dimensions; recognized explicit structured quality/resolution metadata; recognized `4K`/`2160p` tokens in the torrent title or release/file paths; then default `1080p`. A `1440p` marker alone never selects `4K`. Metadata indicating the torrent's Sonarr/transfer origin is not an explicit quality value and cannot force a lower root.

### 3.3 Kodi grouping and item names

11. **Known series identity:** episodes whose metadata identifies the same series are grouped under one human-readable series directory per quality root: `<Series Name> (<Year, if known>)/Season NN/`. Use stable, trusted series identifiers for grouping, not title similarity.
12. Derive the shared series-directory name from canonical metadata for that series. If metadata title is unavailable, use a cleaned series name extracted from the release title or file paths. Varying torrent titles for the same series ID must not create different series directories.
13. If two different series IDs genuinely collide on the same readable series name/year, append the namespaced series ID as a collision suffix. Do not routinely add a torrent hash to a known series directory.
14. **Unknown series identity:** use the torrent release title as the torrent-level directory name and preserve that torrent's original internal file hierarchy. Do not merge unknown series based on title similarity and do not invent IDs. Add a short torrent hash to the fallback directory name only if it is necessary to resolve an actual path collision.
15. For identified movies, group releases by trusted movie identity under a readable `<Movie Name> (<Year, if known>)/` directory in the relevant Kodi quality root. If the movie identity is unknown, use the torrent title and preserve the source torrent's internal hierarchy rather than guessing that separate torrents are the same movie.
16. Keep the existing Kodi playback model: one torrent-level STRM per movie release, no `oindex`; one STRM per playable TV file, with Elementum `oindex` equal to that file's original zero-based FileStats order. Never substitute the sorted path index or TorrServer `/play` file ID.
17. For a normalized Kodi episode, keep the readable name and `SxxEyy`, then add the quality label if known, and place the short torrent hash last before the extension. Example: `Show S01E01 — 720p [a1b2c3d4].strm`; Kodi TV episodes do not get matching item-level NFO sidecars. Movies follow the same suffix order: `<Movie> (<Year>) — 1080p [a1b2c3d4].strm` with a matching movie NFO. If quality is unknown, omit the `— <quality>` portion. All Kodi path components, including directory names and torrent-internal folders for unidentified items, must be Windows/SMB-safe and length-bounded while preserving `.strm`/`.nfo` extensions; Jellyfin's path builder must remain unchanged.
18. Use the approved short-hash convention already documented for the tree. Start with 8 characters and increase the length only if short hashes collide at the same output path. Do not lengthen non-conflicting hashes.
19. If two files in one torrent resolve to the same logical episode and would otherwise have the same destination name, append a source-file ordinal from the original FileStats list (displayed starting at 1) only to the colliding items. This suffix is not added to normal episodes.
20. Do not fabricate episode or season numbers. If the series identity is known and an episode number can be parsed, use it. If an episode number is unknown, preserve a human-readable source filename rather than inventing `SxxEyy`. Use the known season when available; if no season can be inferred, use `Season 00` (existing `tv_unmatched_season = 0` behavior). If series identity is unknown, the original torrent-tree fallback in item 14 takes precedence.
21. Preserve deterministic filename sanitization and UTF-8-safe length handling for both file basenames and directory components. The basename is for human readability; the full torrent hash and source file identity in the manifest remain authoritative.

### 3.4 NFO contract

22. **No human-readable title/name fields are written to NFOs that are generated.** In particular, do not write `title`, `originaltitle`, `sorttitle`, `showtitle`, or equivalent display-name fields. Kodi's observed post-scrape title replacement makes these fields unsuitable; localized names should be obtained through trusted provider IDs and the scraper.
23. Movie NFO behavior remains unchanged: a movie NFO is a Combination NFO containing trusted provider identifiers, technical stream data already available for that media item, and a scraper URL when a trustworthy supported ID is available. Do not add a title/name merely to make the XML look complete.
24. **Kodi TV output creates exactly one `tvshow.nfo` at the root of each identified series directory within each quality root.** It contains trusted series identifiers and the Combination NFO scraper URL when a trustworthy supported ID is available. Preserve only technical fields that are appropriate and already available under the current contract. Do not create `tvshow.nfo` in season folders.
25. **Do not create per-episode `.nfo` sidecars in the Kodi TV tree.** STRM episodes must remain eligible for Kodi's internet scraper to discover episode metadata. Do not create episode NFOs to preserve per-file streamdetails. For an unidentified series, do not create a speculative `tvshow.nfo`; keep the source-tree fallback and let Kodi identify media through its scraper.
26. Jellyfin's existing NFO output behavior is unchanged, including its current per-item NFO generation. Kodi movie NFOs continue to follow item 23; the root-only/no-episode-NFO rule applies to Kodi TV output. Keep all written identifiers and technical metadata grounded in source data; do not invent IDs, years, episode coordinates, or stream characteristics.
27. The NFO contract is intentionally output-specific: Kodi TV prioritizes scraper discovery and therefore uses a series-root `tvshow.nfo` without season/episode sidecars, while Jellyfin retains its existing NFO layout. A software/NFO format version change is required only if the serialized format of a surviving NFO changes, not merely because Kodi episode sidecars stop being emitted.

### 3.5 Identity, manifests, and synchronization

28. Distinguish logical media identity (movie ID, or series ID plus season/episode), release identity (full torrent hash), and physical identity (output path plus source-file identity).
29. The manifest, never a parsed filename or short hash, is the source of truth mapping managed STRM/NFO paths to full torrent hashes and source files.
30. Reconciliation must tolerate shared Kodi series/season directories. Removing or updating one torrent may affect only that torrent's entries; it must never delete other releases' entries or a shared folder that still contains managed files.
31. Remove managed directories only when they are empty and no longer needed. If multiple source files map to the same episode, use the exceptional source-file ordinal rule in item 19 to avoid overwriting.
32. Torrents disappearing from TorrServer are reflected in all enabled output trees at the next sync. Removing a Kodi STRM never removes a source torrent.
33. Unknown/insufficiently identified media uses the source-tree fallback. Only explicit supported TorrServer category values are accepted; blank, anime, or unsupported categories remain `_uncategorized`. There is no external category lookup or title-based guess.

## 4. Development phases

Phases 0–7 document the original v1.4.6 implementation and validation. The follow-up phase records two newly agreed behavior changes; it supersedes the earlier quality-root and Kodi TV NFO rules for the next implementation without rewriting the v1.4.6 history.

### Phase 0 — Freeze the behavior contract — DECISIONS COMPLETE

**Completed planning decisions**

- [x] Confirm that Jellyfin's existing output-tree/grouping behavior is retained.
- [x] Fix the two quality roots, primary-video quality policy, fallback order, unknown-quality behavior, and quality-label normalization.
- [x] Fix normalized Kodi grouping for identified media and source-tree fallback for unknown identities.
- [x] Fix basename suffix order, short-hash collision handling, and the rare duplicate-episode suffix.
- [x] Fix the NFO contract, including omission of all display-title fields and the Combination NFO rules.
- [x] Choose a clean rebuild of development output roots instead of migrating old directory trees.
- [x] Fix manifest ownership and source-deletion safety requirements.

**Implementation note**

These checkboxes mean the decisions are settled, not that code or regression fixtures have already been implemented. Existing Jellyfin/Kodi examples and edge cases still need to become test fixtures in Phase 6.

### Phase 1 — Implement torrent-level quality resolution

**Work**

- Keep exactly `4K` and `1080p` as output quality roots.
- Do not probe media. Inspect only ffprobe JSON already present in TorrServer metadata; cached NFOs may preserve streamdetails but do not classify the quality root.
- Gather structured quality fields and explicit resolution/HDR/DV markers from existing TorrServer metadata/title for display labels only.
- Set the root to `4K` only if embedded TorrServer ffprobe proves 4K; otherwise set it to `1080p`, independently from display-label selection.
- Choose the first available display label by source priority and omit the suffix when no label exists.
- Keep streamdetails only from a payload already attached to TorrServer or an exact-file cached NFO; otherwise generate identity-only NFO.
- Normalize known resolution and HDR/Dolby Vision labels as specified above. Unknown quality goes to `1080p` with no quality suffix.

**Exit criteria**

- A `2160p` title marker may remain in a basename under the `1080p` root when TorrServer has no usable ffprobe payload; root and label remain independent.
- A torrent uses the `4K` root only when its existing TorrServer ffprobe data confirms 4K dimensions; HDR/DV labels are included only when supported by data.
- Missing ffprobe data defaults the root to `1080p`, regardless of title or structured labels; no quality suffix is fabricated when no label is present.
- Per-file NFO stream details remain tied to their source file when already present in a matching NFO/payload; no ffprobe request is performed for missing details.

### Phase 2 — Implement the agreed NFO contract

**Work**

- Remove human-readable display-title/name elements from generated NFOs, including movie, series-root, and episode NFOs.
- Movie NFO: trusted provider IDs + streamdetails only if already available for that source item + a Combination NFO scraper URL when a trustworthy supported ID is available.
- `tvshow.nfo`: trusted series IDs + Combination NFO scraper URL + streamdetails from the deterministic representative release in that quality root; no human-readable title.
- Episode NFO: ordinary episode XML; trusted IDs, known season/episode coordinates, and that source file's `fileinfo/streamdetails` only if already available; no Combination NFO URL.
- Preserve Kodi Combination NFO URL placement/format supported by the current NFO implementation, updating the format version if the new contract requires it.
- Do not issue per-file ffprobe requests. Use technical data already present for a matching source file; NFOs without such data remain identity-only.
- Add fixtures/assertions proving that title-like fields are omitted and provider IDs/scraper URLs/stream details are kept in the correct NFO types.

**Exit criteria**

- NFO contains no title/name fields that could override localized scraper results. Series-root Combination NFOs have representative streamdetails, while episode sidecars retain exact per-file streamdetails.
- The Combination URL is present only in movie and series-root NFOs and only when a reliable supported ID exists.
- Episode NFO has no Combination URL and preserves correct season/episode coordinates and per-file technical information.
- Kodi and Jellyfin output reuse a valid common NFO representation; there is no speculative output-specific split.

### Phase 3 — Implement logical identity and Kodi path planning

**Work**

- Resolve movie/series IDs only from trustworthy metadata already attached to TorrServer; do not enrich IDs from external providers.
- For a known series ID, map torrents and source files for that series into one Kodi series directory per quality root; derive its human-readable name/year from canonical series metadata.
- For different IDs that collide on the same series name/year, append the namespaced series ID only to resolve that folder collision.
- For an unknown series ID, use the torrent release title for the torrent-level directory and preserve the original internal file hierarchy. Never group unknown series by textual similarity.
- For known series with a missing episode number, do not manufacture one. Use the inferred season when possible, otherwise `Season 00`, and preserve the readable source filename.
- For known movie IDs, group releases by logical movie identity under one readable movie directory per Kodi quality root. For unknown movie IDs, preserve each torrent's source hierarchy instead of guessing from title similarity.
- Keep source `FileStats.order` separately from sorted/path order; it is both needed for Elementum `oindex` and for the rare collision suffix (displayed ordinal is original order + 1).
- Plan item basenames so the optional quality label appears before `[short-hash]`; omit the label if unknown. Increase the short hash only when a path collision actually occurs.

**Exit criteria**

- Multiple releases with the same trusted series/movie ID converge on one logical Kodi folder per quality root.
- Differently named torrents for the same identified series do not create duplicate series folders.
- Unknown-identity torrents preserve their own inner hierarchy and are not accidentally merged.
- Duplicate file mappings for the same episode are handled only by the rare file-ordinal suffix; normal names remain clean.

### Phase 4 — Build the Kodi tree independently

**Work**

- Implement the normalized Kodi TV tree: `tv/<quality-root>/<series> (<year, if known>)/Season NN/` for identified series.
- Implement the normalized Kodi movie tree: `movie/<quality-root>/<movie> (<year, if known>)/` for identified movies.
- For unknown identities, keep the torrent-title directory and original torrent internal file structure.
- Keep readable names; do not routinely put IDs or hashes in series/movie directory names. Use a series ID only to resolve a real series-folder collision; use an eight-character torrent hash in item basenames.
- For identified TV episodes, produce names like `Series S01E01 — 720p [a1b2c3d4].strm` and the matching `.nfo`. If quality is unknown, omit `— <quality>`. Hash stays after the quality text and before the extension.
- For identified movie releases, retain the torrent-level Elementum link and use names like `Movie (Year) — 1080p [a1b2c3d4].strm` with matching NFO.
- Keep `oindex` equal to original zero-based FileStats order for TV; movies remain torrent-level and omit `oindex`.
- Preserve safe component sanitization, UTF-8 truncation, collision prevention, atomic writes, and playback URI encoding.
- Do not change Jellyfin's path builder or directory-grouping algorithm. Add regression tests before changing any shared helper that could affect Jellyfin paths.

**Exit criteria**

- Repeated syncs create deterministic paths without duplicate directories or overwritten releases.
- Series grouping, release labels, hash suffix ordering, and fallback structures match the approved examples.
- Elementum playback URI, movie torrent-level behavior, and TV `oindex` remain correct.
- Jellyfin output layout and path-building behavior match its pre-change fixtures.

### Phase 5 — Manifest, reconciliation, and clean rebuild

**Work**

- Keep independent Jellyfin/Kodi manifests and root markers. The manifest maps each STRM/NFO to full torrent hash, source path/file identity, and output-relative paths.
- Make the shared Kodi series/season folder safe under additions, updates, and removals from multiple torrents. A torrent sync must only reconcile that torrent's manifest entries.
- Never use the visible filename, display quality, short hash, or shared directory name as the authoritative source-torrent identity.
- Because this is still development and existing trees do not need to be retained, do not implement a directory-tree migration. Use a documented clean rebuild of the dedicated Jellyfin and Kodi output roots and their manifests/root markers.
- The reset/rebuild procedure must stop the scheduled service/timer and ensure reverse deletion is disabled while old output state is being cleared. Remove only the explicitly configured managed output roots/state, never an arbitrary parent directory. Then recreate markers/manifests and run a fresh sync.
- After the clean rebuild, verify that missing old paths cannot be interpreted as user-deleted Jellyfin STRMs and cannot remove TorrServer torrents.
- Keep reverse deletion restricted to the explicitly enabled Jellyfin flow using `action=rem`; Kodi is read-only and `action=drop` is forbidden.
- Bump the manifest format version if the stored schema/identity mapping changes. No backward path-migration routine is required for the development-tree reset, but malformed/mismatched manifests must still fail safely.

**Exit criteria**

- A clean rebuild is repeatable and does not trigger unintended source-torrent removals.
- Removing or updating one release removes only its managed entries; other torrents sharing the same series/season folders remain intact.
- Empty managed directories are cleaned only after the last dependent entry is gone.
- Kodi STRM deletion has no source-side effect; only an explicitly enabled tracked Jellyfin deletion can invoke `action=rem`.
- No code path invokes `action=drop`.

### Phase 6 — Automated tests and integration fixtures

**Work**

- Add regression fixtures for current Jellyfin paths and Kodi playback behavior before changing path generation.
- Test quality-root versus quality-label with 480p/720p/1080p/1080i/1440p/2160p and HDR/DV examples.
- Test no `/ffp/` or external-source requests, strict ffprobe-only root classification, display labels from TorrServer data, and missing ffprobe (`1080p` root).
- Verify that quality is determined from the primary torrent video, while other playable files retain their own per-file stream details in their NFOs and do not change the torrent label.
- Test two or more releases for one episode, multiple episodes in one release, a rare duplicate logical episode within one torrent, and short-hash collision extension.
- Test grouping of one series ID across releases with different torrent titles/internal file trees and different series IDs with the same human-readable name/year.
- Test unknown series/movie IDs: torrent-title directory and original internal file tree remain intact; no ID or entity is invented and no fuzzy merge occurs.
- Test missing season/episode coordinates without fabricated numbers, including `Season 00` fallback.
- Test movie-level Elementum STRM without `oindex`, TV file-level STRM with original zero-based `oindex`, and correct encoded playback URLs.
- Test NFO field allowlists: no title-like fields; movie and series-root Combination NFO URLs only when IDs exist; ordinary episode NFO has no scraper URL; representative series-root and exact per-file stream details are preserved.
- Test long Unicode names, sanitization, deterministic output, independent manifests, root markers, idempotent reconciliation, dry-run, and safe clean reset.
- Test that output path changes or reset cannot be mistaken for user-triggered Jellyfin source removal and that no Kodi code can call TorrServer removal.

**Exit criteria**

- All unit and integration tests pass.
- No external metadata lookup can override TorrServer identity, category or quality.
- No test permits Kodi-side source deletion or `action=drop`.
- Jellyfin path/grouping regression tests pass.

### Phase 7 — Real-player validation, documentation, and release

**Work**

- On the mini-PC, stop the timer/service and use the documented clean reset on the dedicated output roots. Start with reverse deletion disabled.
- Generate the new Kodi tree and rescan a test Kodi library. Verify one directory per identified series per quality root, visible quality/hash choices, localized scraper names, and correct Elementum playback.
- Verify that NFO title/name fields are absent and Kodi does not have its localized names overwritten after scraping.
- Validate Jellyfin playback/scanning and localized naming from IDs; technical ffprobe data may be present in NFO even though Jellyfin does not treat it as the effective stream data.
- Verify multi-release cleanup, torrent disappearance reflection, and the explicitly enabled Jellyfin reverse-delete path separately. Never test by enabling reverse deletion during a clean reset.
- Update README, architecture, configuration/NFO references and CHANGELOG to reflect shipped behavior.
- Update software, manifest, and NFO format versions only alongside the corresponding implementation and tests. No version number changes are part of this planning update.

**Exit criteria**

- Kodi and Jellyfin real-player checks pass on the mini-PC.
- A clean rebuild and follow-up sync work without duplicate entries or unintended torrent removal.
- Release notes clearly distinguish the new Kodi tree from the unchanged Jellyfin folder/grouping logic.

### Phase 8 — Apply the new quality-root fallback and Kodi TV NFO policy

**Status: implementation prepared for v1.4.7; GitHub Actions CI passed (33 tests); mini-PC acceptance remains a release gate.**

**Work**

- Keep ffprobe data already attached to TorrServer as the authoritative quality evidence when it contains usable video dimensions. A maximum dimension of at least 3840 selects `4K`; usable lower dimensions select `1080p`.
- If the embedded ffprobe payload is missing, invalid, or does not provide usable video dimensions, recognize only clear `4K` or `2160p` release-title markers as a fallback for the `4K` root. A title marker must not override usable ffprobe data that proves a lower resolution; `1440p`, codec names, and source tokens alone must not select `4K`.
- Keep the displayed quality label separate from root classification. If the title provides an explicit `4K`/ `2160p` marker but no other quality data is usable, the label may be derived from that marker; do not invent HDR/DV.
- Make Kodi TV NFO generation output-specific: create one `tvshow.nfo` in the root of each identified series directory per quality root, and never create a `tvshow.nfo` in a season folder or an episode-level `.nfo` sidecar. Do not create a speculative series-root NFO for unidentified series.
- Keep Kodi movie NFO behavior and Jellyfin's entire existing path/grouping/NFO behavior unchanged.
- Ensure Kodi's manifest/reconciliation treats the series-root `tvshow.nfo` as a shared managed file: adding or removing one release must not delete it while another release still uses that series root; remove it only when no managed records reference it.
- Add regression cases for usable 4K and non-4K ffprobe payloads, absent/invalid/unusable payloads with and without explicit title markers, conflicting technical dimensions and title markers, and false-positive title tokens.
- Add NFO tests proving that Kodi has a single series-root `tvshow.nfo`, no season- or episode-level NFOs, no root NFO for an unidentified series, unchanged Kodi movie NFOs, and unchanged Jellyfin NFO output.
- On the mini-PC, run a clean sync and rescan the Kodi test library. Confirm that internet scraping resolves episode metadata, localized display names are not overwritten by NFO title fields, and Elementum playback and multi-release reconciliation still work. Update applicable documentation and the changelog when implementation is shipped.

**Exit criteria**

- The quality root follows the technical-first/title-fallback rule exactly, with no additional ffprobe calls or external lookups.
- Kodi TV contains only the identified series-root `tvshow.nfo` and no NFO in season folders or beside episode STRMs; Kodi movie and Jellyfin NFO behavior are unchanged.
- Removing or updating one torrent never removes a shared `tvshow.nfo` still needed by another release.
- Regression tests and real Kodi scraper/playback checks pass on the mini-PC.
### Phase 8b — Bound Kodi path components and prevent overlong directories

**Status: implementation, regression tests, CI, and mini-PC path acceptance complete.** GitHub Actions passed 36 tests; the clean rebuild and Windows/SMB component audit passed on 2026-10-14. The formal release tag remains a separate publication step.

**Reason**

The mini-PC dry run for *The Prestige* produced a Kodi movie-directory component of 259 UTF-8 bytes, exceeding the common Linux filesystem component limit of 255 bytes. `bounded_kodi_leaf()` already limits STRM/NFO basenames, but `sanitize_kodi_component()` only replaces Windows-incompatible characters and does not limit length. `clean_media_component()` can therefore create an overlong directory even though the item filename itself is bounded. This is a coverage gap, not a reason to remove the existing Windows/SMB sanitization.

**Work**

- Keep the existing Kodi-only Windows/SMB sanitization: replace forbidden Windows filename characters, protect reserved device names, remove trailing dots/spaces, and preserve real `.strm`/`.nfo` extensions. Do not weaken or remove this behavior.
- Add one shared bounded-component helper for Kodi paths. Apply Windows-safe normalization and then enforce a conservative maximum of 255 UTF-8 bytes per component, including any collision suffix. Truncate only on UTF-8 character boundaries.
- Preserve short names exactly. For a component that must be shortened, retain a readable prefix and add a deterministic short identity suffix where needed. The suffix must fit inside the byte budget; do not generate unstable names from process order or timestamps.
- Apply the bound to every generated Kodi directory and file component, including normalized movie/series directory names, fallback torrent-title directories, and torrent-internal folders. Keep the existing filename-specific helpers responsible for their quality/hash suffixes and extensions, while ensuring their results also satisfy the common component invariant.
- Resolve collisions **after** Windows normalization and length truncation. Different long names that collapse to the same shortened component must remain distinct using a stable provider identity or torrent hash; do not rely on names before normalization to guarantee uniqueness.
- Do not change Jellyfin path generation, existing short Kodi names, quality labels, playback URIs, `oindex`, manifest identity semantics, NFO behavior, or deletion safeguards.
- Do not migrate test STRM trees or manifests during this development cycle. For acceptance, stop the service/timer and clear only the configured generated Jellyfin/Kodi output roots, including manifests and root markers, then rebuild from TorrServer inventory. Preserve the configuration and TorrServer data.
- Add regression tests using the *Prestige* title/path from the mini-PC case and adversarial long Unicode names. Assert that every path component in generated Kodi STRM/NFO paths is at most 255 UTF-8 bytes, Windows-incompatible characters and reserved names remain handled, UTF-8 is never split, extensions and quality/hash suffixes survive, truncation collisions are resolved, and repeated syncs do not churn names or damage manifest reconciliation.
- Test that nested source folders for unidentified torrents are bounded too, not only the top-level movie/series directory. Verify representative paths over the actual Windows/SMB share; treat total-path-length behavior as a separate client/configuration constraint rather than assuming a per-component limit guarantees every full path is portable.

**Exit criteria**

- The exact 259-byte *Prestige* directory case produces a valid, stable Kodi path with no component exceeding 255 UTF-8 bytes.
- All generated Kodi path components remain Windows/SMB-safe after truncation, and collision tests prove that distinct items do not merge or overwrite one another.
- Existing short names, `.strm`/`.nfo` extensions, quality/hash conventions, Elementum playback behavior, manifest reconciliation, and all Jellyfin paths remain unchanged.
- New regression tests pass in CI and on the mini-PC before ordinary synchronization and publication of the v1.4.7 tag.
- Acceptance starts from clean generated output roots; no data migration is attempted, and the TorrServer inventory/configuration remain untouched.

### Phase 9 — Correct quality-root evidence precedence

**Status: implemented in v1.4.8; CI passed, mini-PC acceptance pending.**

**Reason**

Mini-PC dry-run validation showed releases whose torrent/file paths contain explicit `2160p` markers being placed in `1080p` when the torrent title and embedded ffprobe payload do not expose usable quality evidence. The current `default_1080p` fallback is a safe default, not proof that the release is truly 1080p. Likewise, the fact that a torrent arrived through the Sonarr-1080 workflow or another transfer service does not guarantee its actual quality: users may manually select a release outside the instance's usual quality policy.

**Work**

- Keep the classifier TorrServer-only. Do not call ffprobe, request `/ffp/{hash}/{file_id}`, or query external metadata providers.
- Apply this quality-root evidence order, stopping at the first recognized, usable source:
  1. **Existing ffprobe dimensions:** use valid video-stream dimensions already embedded in TorrServer metadata. A maximum dimension of at least 3840 selects `4K`; valid lower dimensions select `1080p`. This evidence is authoritative over all text/metadata hints.
  2. **Explicit structured quality in TorrServer metadata:** inspect recognized fields whose semantics describe the release's actual resolution. A recognized 4K-class value selects `4K`; a recognized lower-resolution value selects `1080p`. Ignore values that do not unambiguously identify resolution and fields that only denote an import source, Sonarr instance/quality profile, or intended download policy.
  3. **Explicit release markers:** when the higher-priority sources are absent/unusable, inspect standalone `4K`/`2160p` markers in the TorrServer torrent title and release names present in its file paths. A recognized marker selects `4K`. Do not infer 4K from source/codec labels alone, and guard against partial-token false positives.
  4. **Default:** if none of those sources supplies usable evidence for 4K, use the `1080p` root. This is a catch-all folder, not a claim that the content is actually 1080p.
- Do not treat the Sonarr-1080 instance, its import/transfer route, or other provenance indicators as quality evidence. They must not downgrade a torrent when stronger embedded metadata or explicit release markers identify 4K. The same applies to any source-workflow label: ingestion origin is not a substitute for media quality.
- Keep the root decision separate from the displayed quality label. A path marker may select the root but must not fabricate an HDR/DV label or otherwise override the existing label-source policy.
- Add tests for all four evidence stages; conflicts between dimensions, structured metadata, torrent title, and release paths; manual 4K imports through the Sonarr-1080 workflow; false-positive tokens; and the default when no usable evidence exists.
- Preserve the policy that no new ffprobe request or external lookup is made and that all non-4K qualities share the `1080p` root.

**Exit criteria**

- The first available recognized evidence source determines the root in the order above.
- Usable ffprobe dimensions and recognized structured quality metadata are never overridden by title/path text.
- Explicit release-level `4K`/`2160p` markers in file paths can select `4K` even when the torrent entered through Sonarr-1080, provided no higher-priority contradictory evidence exists.
- `1080p` remains the default only when no higher-priority source supports 4K; the folder/source workflow itself is never treated as proof of resolution.
- All regression tests pass, including the mini-PC dry-run cases, before the updated classifier is used for ordinary synchronization.

### Phase 10 — Backward-compatible orchestration and run reports for torr2jellyfin

**Status: deferred by decision; explicitly excluded from v1.4.8.** This phase must not change or remove the existing standalone workflow.

**Goal**

Allow `torr2strm` to run either as a standalone synchronizer under its existing CLI/systemd timer, or as the execution engine launched and monitored by the Jellyfin plugin `torr2jellyfin`. Both modes must use the same synchronization implementation, configuration semantics, manifests, output layout, and safety rules.

**Work**

- Preserve the existing standalone interface: `--config`, `--dry-run`, `--version`, the current TOML configuration, and operation via `torr2strm.service` + `torr2strm.timer`. Do not make the Jellyfin plugin a mandatory dependency.
- Define an explicit deployment/operation choice: (a) standalone automatic mode, where systemd timer controls regular synchronization; or (b) plugin-controlled mode, where the plugin initiates runs and owns the user-facing schedule. Document how to ensure the timer does not start duplicate cycles in plugin-controlled mode.
- Prefer a one-shot CLI/service invocation over adding a permanently running HTTP server in the first integration version. Choose the exact plugin-to-process/systemd launch mechanism with least privilege; do not grant the Jellyfin process unrestricted root execution.
- Add a non-mutating health/check command (for example `--check`) that validates the configuration, reachability of TorrServer, output-root state, and relevant filesystem access. It must not execute a normal synchronization or alter media trees/manifest state. Clearly distinguish a binary/version check from a full dependency health check.
- Add a versioned machine-readable JSON run report (for example through `--report-json PATH`) independent of human-readable logs. The report should include run ID, service/software and report-schema versions, start/end time, overall state, exit status, configured output roots, aggregate counts, warnings, fatal errors, and per-item/per-output error summaries where practical.
- Report meaningful change information by logical subdirectory, at minimum `movie/4K`, `movie/1080p`, `tv/4K`, and `tv/1080p`, while also handling `_uncategorized` and any future/other generated subdirectories. Track changes using the synchronizer's own reconciliation operations/manifest, not by requiring the plugin to duplicate manifest interpretation or rescan the filesystem independently.
- Capture additions, updates, removals and any other changes to STRM/NFO files relevant to Jellyfin scanning. Do not infer that a directory changed solely because the manifest timestamp or whole manifest file changed.
- Distinguish successful completion, completion with per-item warnings/errors, fatal run failure, and cancellation/interruption. The current behavior may return success for a run with recoverable per-torrent failures, so the JSON report must not equate exit code zero with a completely clean media run.
- Publish the report atomically and make its schema durable/documented. Write useful failure information even when configuration loading or the source request fails, as far as the invocation context permits. Retain normal logs for diagnostics.
- Ensure the same inter-process lock protects every execution entry point: manual CLI, systemd timer, and plugin-triggered execution. The existing `flock` wrapper in the systemd unit alone does not protect a caller that invokes the Python script directly. Move locking into a common launcher/service entrypoint or another shared mechanism and test contention explicitly.
- If plugin-controlled mode is active, there must be one authoritative automatic scheduler. Avoid an active systemd timer plus a separate plugin timer unless an explicit supported coordination design prevents duplicate runs. Manual standalone execution should remain available where operationally safe.
- Add tests for report schema/versioning, empty and unchanged syncs, additions/updates/removals in each logical subdirectory, uncategorized items, partial item failures, fatal configuration/source failures, cancellation, concurrent launch attempts, and compatibility of existing standalone CLI/timer operation.
- Document the integration contract for `torr2jellyfin`: invocation method, check semantics, exit codes, report path/schema, status meanings, per-directory change semantics, lock behavior, and mode-selection procedure.

**Exit criteria**

- Existing CLI and standalone systemd-timer behavior continue to work unchanged for existing users.
- Plugin-triggered runs execute the same synchronizer exactly once, cannot mutate the output concurrently with another run, and return a durable structured report.
- The report accurately identifies which logical output directories had media-file changes, including removals, and distinguishes clean success, partial errors and fatal failure.
- The plugin can decide whether to scan each Jellyfin library using the report without parsing human-readable logs or independently reimplementing the manifest logic.
- The standalone and plugin-controlled installation modes are documented and covered by regression tests; the Jellyfin plugin is not a runtime requirement for standalone installations.

### Phase 11 — Isolate temporarily unavailable torrents and preserve their existing output

**Status: implemented in v1.4.8; CI passed, mini-PC acceptance pending.**

**Reason**

Currently, `_get_snapshot_list()` raises a fatal error if a torrent appears in the TorrServer inventory but its file structure (`FileStats`) remains absent after the metadata-load request and bounded wait. Because this happens before output reconciliation starts, one problematic torrent aborts the entire synchronization cycle. The intended improvement is to let healthy torrents synchronize while ensuring a temporarily unreadable torrent is not mistaken for a source deletion and its existing Jellyfin/Kodi STRM/NFO tree is not removed.

**Work**

- Separate a globally unusable source inventory/API failure from a recoverable per-torrent metadata failure. A failed list request, structurally invalid inventory, or other error that makes the overall source snapshot untrustworthy may remain fatal; a single hash whose details/FileStats are temporarily unavailable should be isolated.
- Track hashes that are definitely present in the raw TorrServer inventory but were deferred because `action=get`, metadata loading, `FileStats` parsing, or another explicitly recoverable per-item source step failed. Record a structured warning with hash, stage, reason, and retry-on-next-run semantics.
- Continue snapshot parsing, quality processing, and output synchronization for all other healthy torrents. Report deferred/unavailable counts separately from deterministic skips such as a valid torrent with no playable video files.
- Protect each deferred hash during reconciliation. If either output manifest already contains that hash, retain its previous manifest record and its managed directory/STRM/NFO files unchanged; do not reinterpret the absent new snapshot as `torrent_missing_on_torrserver`, and do not prune shared Kodi series/season content still referenced by the retained record.
- If a deferred hash has never been materialized, do not invent a file tree without valid FileStats. Record it as deferred and retry on the next scheduled run.
- Keep the meaning of “source removed” strict: only a hash absent from a successfully retrieved TorrServer inventory is eligible for the normal source-disappearance cleanup path. A hash visible in inventory but missing metadata is not confirmed removed.
- Once valid metadata becomes available on a later run, process the hash normally and reconcile its tree against the new verified file list. Retention while deferred must not prevent legitimate updates or removals after a later successful snapshot.
- Ensure deferred hashes are protected in both Jellyfin and Kodi, including shared Kodi series roots and manifests; do not enable Kodi reverse deletion and do not weaken the existing opt-in Jellyfin deletion policy.
- Add tests for: one failing FileStats hash alongside healthy hashes; preservation of existing STRM/NFO files and manifest records in both outputs; a first-seen deferred hash creating no guessed output; genuinely absent source hashes still being cleaned up; recovery after FileStats become available; and truly global source/API failure remaining fatal. Verify summary counters and exit/report semantics distinguish a partial/deferred run from complete success.

**Exit criteria**

- A single temporary FileStats/metadata failure no longer aborts synchronization of otherwise healthy TorrServer items.
- Existing output files and manifest records for deferred hashes remain byte-for-byte unchanged until a valid later snapshot is available.
- Deferred hashes cannot be removed from output trees merely because the current run could not read their file structure.
- Confirmed source disappearance, intentional Jellyfin reverse deletion, shared Kodi-folder safety, and normal successful reconciliation retain their current behavior.
- Automated regressions pass before the resilience behavior is deployed to scheduled synchronization.

### Phase 15 — Stable Kodi series naming and quality-unresolved retention

**Status: implemented in v1.4.12 and accepted on the reference mini-PC on 2026-10-23 for the tested scenarios.** Identified during reference mini-PC diagnosis on 2026-10-23; the canonical title/year and quality-unresolved retention fixes were verified with a controlled migration and a subsequent idempotent run. The timer was re-enabled after that acceptance.

**Reason**

The Kodi series directory changed between syncs from `The White Lotus (2021)` to `The White Lotus (2022)` and back. The current canonical-name candidate pool is derived from `quality_ready`, so a release whose quality could not be resolved in a run is excluded from naming even if its torrent and trusted series identity remain present in TorrServer. When the candidate pool changes, the directory year can change and reconciliation can move STRM/NFO paths. A related risk is that an in-inventory torrent omitted from `quality_ready` may not appear in the next manifest; it must not be treated as a confirmed source disappearance merely because quality preparation failed.

**Agreed behavior**

- For an identified series, compute its canonical Kodi directory identity/name from the successfully read TorrServer inventory snapshots, not only from `quality_ready`. Use trusted series IDs already present in TorrServer metadata; do not contact TMDb or any other external metadata provider.
- Choose the display title using the existing supported explicit-title priorities and a deterministic tie-breaker. Determine the year separately: collect valid series-year candidates from all available releases of that series, across seasons and quality roots, using the existing metadata/title evidence; choose the numerically smallest valid year. If no valid year is available, omit it. Do not let quality readiness, input order, or quality root select a different canonical year.
- Use the same canonical series name/year for that trusted series identity in each Kodi quality root. Keep the existing collision handling for distinct series IDs that resolve to the same readable name/year.
- Separate source-inventory presence from output materializability. If a hash is present in a successfully read TorrServer inventory but its quality resolution is temporarily unresolved, retain its previous managed manifest records and STRM/NFO files rather than treating its omission from `quality_ready` as a source deletion. It must not cause canonical series naming to fall back to another release for that run.
- When a valid quality-ready snapshot becomes available again, reconcile the item normally against its verified metadata and file list. A hash genuinely absent from a successfully retrieved TorrServer inventory remains eligible for normal source-disappearance cleanup.
- Keep deterministic permanent skips distinct from transient failures. In particular, a valid inventory entry with no playable video files (for example, the known Blu-ray ISO case) must not generate a guessed output tree; define and test its explicit disposition so preservation for transient quality failures does not become indefinite retention of invalid media.
- Preserve the existing output safety contract: Kodi remains read-only with respect to TorrServer, `action=drop` is never used, and Jellyfin path/grouping behavior is not redesigned.

**Regression tests**

- Same trusted series ID appears in multiple seasons/releases with years 2021 and 2022: the canonical directory consistently uses 2021 regardless of input order, which releases are quality-ready, and whether releases are assigned to different quality roots.
- Temporarily unresolved quality for one release does not rename the shared series directory, move healthy episode links between year-named directories, or remove the previous managed files/manifest records for that still-present hash.
- Recovery after quality resolution succeeds reconciles the torrent normally; a hash genuinely absent from a successful source inventory is still cleaned up.
- A permanent no-playable-video skip creates no speculative STRM tree and follows the explicit skip/retention policy; Kodi never triggers TorrServer deletion.
- Repeat sync after recovery is idempotent and leaves canonical paths unchanged.

**Exit criteria**

- The canonical Kodi series title/year is deterministic over the complete available inventory and cannot fluctuate solely because `quality_ready` membership changes.
- A torrent still present in a valid TorrServer inventory cannot lose previously managed output solely because quality resolution failed for that run.
- Temporary unresolved quality, permanent non-playable skips, global inventory failures, and confirmed source disappearance have distinct, tested reconciliation semantics.
- Automated regressions pass and a reference mini-PC dry run confirms stable Kodi paths and manifests before `torr2strm.timer` is re-enabled.

### Phase 16 — Prevent redundant permission changes from triggering Jellyfin filesystem events

**Status: implemented in v1.4.12 and accepted on the reference mini-PC on 2026-10-23 for the tested scenarios.**

**Permission-policy decision**

Keep the current explicit per-object mode policy: `0666` for managed files and `0777` for managed directories. Inherited permissions using `setgid` or default ACLs are out of scope for this phase. Phase 16 must prevent redundant `chmod` calls without narrowing these target modes.

**Problem and evidence**

- Jellyfin's library monitor watches filesystem attribute changes in addition to file/directory creation, deletion, rename, write time, and size. A permission change can therefore emit a watched event even when file contents and modification time are unchanged.
- In the installed source, `_write_strm()` and `_write_nfo()` call `os.chmod(path, 0o666)` for existing files whose content already matches the planned content. `_mkdir()` calls `os.chmod(path, 0o777)` for existing directories. These calls are unconditional outside dry-run mode, even when the current permission bits already match the requested mode.
- During the 2026-10-23 no-op run, the summary was `created=0 updated=0 unchanged=304 failed=1`. Representative series/season directories and existing NFOs had old `mtime` values but `ctime` values clustered around the run. This points to metadata-only churn rather than content or directory-tree changes.
- Periodic completion messages for Webhook item-added/item-deleted notifier tasks do not prove that new media were added or that Jellyfin ran a full-library scan. Use explicit watcher/scan entries to assess the scope of any refresh.

**Implementation**

- In all three sites (`_write_strm()`, `_write_nfo()`, and `_mkdir()`), compare the current permission bits with the desired mode before calling `chmod`. Apply `chmod` only when they differ. Preserve target modes: `0666` for managed STRM/NFO files and `0777` for managed directories.
- Keep normal file creation/content replacement, atomic writes, reconciliation, and output paths unchanged. This is a narrowly scoped filesystem-event fix, not a redesign of Jellyfin monitoring or of torr2strm synchronization.
- Add regression tests for each of the three paths: no `chmod` when the target mode is already correct, and `chmod` still occurs when the mode differs and must be corrected.

**Reference mini-PC validation**

- The timer remained stopped during installation, preflight, dry run, and controlled sync. Source/version checks and the pre-release CI checks passed.
- The second live sync reported `created=0 updated=0 unchanged=304 failed=1`; a snapshot comparison across 3,401 filesystem objects found no added/missing paths, timestamp/type changes, or permission corrections.
- Jellyfin logs for 12:10–12:39 showed periodic Webhook notifier completions roughly every 91 seconds, but no explicit scan/refresh/watcher entries in the filtered lines. The dashboard showed the last full-library scan was about four hours earlier and took about one minute. This is adequate practical evidence for acceptance, while not proving that no incremental refresh happened.
- Phase 16 is accepted for the tested scenarios. `torr2strm.timer` was enabled at 12:52:38 +05. The immediate catch-up run (12:52:38–12:53:05) and two normal periodic runs (12:57:39–12:58:05 and 13:02:40–13:03:07) all exited 0 with `created=0 updated=0 unchanged=304 failed=1`. Jellyfin's filtered log showed the same ~91-second Webhook notifier cadence, including one message before the 13:02:40 run, and no explicit scan/refresh/watcher entries. No scan/watch anomaly was observed across the two periodic cycles; this is practical observation, not proof that incremental refreshes never occur.

**Exit criteria**

- [x] Automated tests cover all three call sites and pass in CI.
- [x] Correct permission bits are retained without invoking `chmod`; incorrect bits are repaired.
- [x] A reference mini-PC no-op sync with no created/updated outputs caused no mass metadata-only timestamp churn in existing managed paths.
- [x] Jellyfin scan/refresh evidence was reviewed and the version accepted for the tested scenarios; limitations of the log evidence are documented.

### Phase 17 — Preserve category across metadata reloads and defer uncertain category changes

**Status: implemented and published in v1.4.14; reference mini-PC installation and first live-sync verification completed on 2026-10-27 for the observed inventory.** The 56-test suite and GitHub Actions CI/release workflow succeeded. Triggered by the Baywatch (1989) directory churn observed on the reference mini-PC on 2026-10-25. The missing fallback in the post-metadata-reload code path is confirmed; the historical category value returned by TorrServer during the incident was not logged, so a transient TorrServer-side category omission remains a hypothesis rather than a proven source-side fault.

**Problem and evidence**

- Two consecutive torr2strm runs, at approximately 11:07 and 11:12 +05, logged METADATA_LOAD and METADATA_READY for the same Baywatch S03 torrent hash.
- In the first run, Jellyfin output moved that hash from tv/... to _uncategorized/... with reason=identity_changed. Kodi then removed 22 previously managed episode STRMs as unreferenced and pruned the empty Season 03 directory. The next run moved the same hash back to tv/... and recreated the season directory and episode links.
- arr2torr reported candidates=0 and submitted=0 around the event; TorrServer's listed torrent count remained 271. These observations do not support a newly imported torrent as the trigger.
- In _get_snapshot_list(), the ordinary action=get path already fell back to the category from action=list when the detail response had no category. The post-load refreshed action=get path did not apply that fallback and passed an empty category to parse_snapshot(), which mapped it to _uncategorized. Candidate v1.4.14 applies the fallback consistently and preserves managed output if neither current response supplies a category and prior manifests provide a trusted category.
- Current read-only queries returned category=tv for the Baywatch hash. They cannot establish what TorrServer returned during the two historical runs.

**Implementation**

- Retain the category from the original action=list item throughout per-torrent snapshot acquisition. Validate fallback values against the existing supported set (movie, tv); do not infer category from titles, file paths, external providers, or import provenance.
- After the metadata-loading/retry loop obtains a refreshed action=get response, apply the same missing-category fallback before parse_snapshot(). Use the refreshed response when it supplies a supported category; use the validated list category only when the refreshed category is absent or blank. Do not silently overwrite an explicit unsupported category with a different category.
- If neither response supplies a trusted category and the hash already has a managed manifest record with a trusted movie/tv category, treat the category as temporarily unresolved for that run. Defer that hash and preserve its previous manifest records and output files instead of moving it to _uncategorized or cleaning up its old paths. Reconcile normally when a trusted category becomes available again.
- Keep the existing policy for explicit unsupported categories: they map to _uncategorized; do not add title-based guesses or external category enrichment.
- Add concise diagnostics that distinguish list-category fallback, refreshed-response category, and category-unresolved deferral, without dumping full torrent metadata into logs. Ensure a deferred category cannot be mistaken for a confirmed source disappearance.

**Regression tests**

- A torrent whose list entry has category=tv, whose initial action=get has no FileStats, and whose post-load response has FileStats but no category retains tv and its normalized Kodi/Jellyfin paths.
- The same fallback behavior works for movie; a supported category returned by the refreshed detail response takes precedence over the fallback.
- An explicitly unsupported category remains _uncategorized; category is never guessed from the title or file tree.
- When all category responses are missing and a previous manifest record has a trusted category, both output manifests and managed files are retained for that run. A later valid response recovers normally; a hash genuinely absent from a successfully retrieved inventory still follows normal source-disappearance cleanup.
- A repeat sync after recovery is idempotent and does not emit a spurious RENAME ... reason=identity_changed.

**Exit criteria**

- [x] The complete local suite passes: 56 tests, including regressions for both movie and TV category fallback, refreshed-category precedence, explicit unsupported categories, and retention/recovery when category is unresolved.
- [x] GitHub Actions passed the complete suite for PR #18 (56 tests); the v1.4.14 release workflow also passed.
- [x] The reference mini-PC dry run planned no renames or managed-file removals for the current inventory; a category fallback was observed. The exceptional Baywatch-style category transition was not replayed as a live mutation.
- [x] Automated validation confirms that unresolved category metadata preserves both prior manifest records and managed files; explicit unsupported categories remain _uncategorized.
- [x] Confirmed a further live no-op run after installation and restoration of the monotonic timer: `torrents=431 quality_ready=431 quality_unresolved=0 created=0 updated=0 unchanged=862 failed=0`. The source inventory count differed from the first live run, so this confirms a clean run for the then-current inventory, not identical source inventory across both snapshots.

### Phase 18 — Structured, user-facing Apprise notifications

**Status: implemented in v1.4.13 and carried forward into installed v1.4.14.** The shared Apprise route was delivery-tested on the reference mini-PC on 2026-10-22; the upgrade preserved the existing notification configuration and state. The implementation preserves current media-tree, manifest, NFO, TorrServer-removal, and Apprise gateway contracts.

**Problem**

Apprise currently forwards most captured `WARNING` and `ERROR` log lines directly. Exact-string deduplication is not semantic grouping: a single problem affecting multiple files or torrents appears as multiple technical bullets, while different reasons may be collapsed into an unhelpful generic presentation. Some recoverable or successful operations are logged at warning level, and some exception messages omit the actual failure detail. The `TORRENT_DEFERRED` example can repeat the torrent hash as both `hash` and `reason` (notably when `action=get` returns HTTP 404), leaving the user unable to tell what happened.

**Planned behavior**

- Separate diagnostic logging from user-facing notification rendering. Preserve technical event codes, paths, hashes, file IDs, tracebacks, and detailed per-file records in the local journal; do not use raw log lines as the notification model.
- Build structured notification events with an event type, severity, output tree, canonical torrent identity, media/release title when available, concise reason, consequence, and retry/next-action information where applicable.
- Group events by problem type and media/torrent. Emit one plain-language description of the problem, followed by affected media; within a media block, list affected source files and conflicting destination names when relevant. Multiple distinct problems for the same media remain separate bullets under the same media heading.
- Reuse inventory/list metadata to resolve torrent titles even when a later TorrServer request fails. Use the canonical hash as an explicit fallback when no reliable title is available; never invent a media name.
- Preserve actionable causes for source failures. Distinguish at least HTTP 404/not-found, connection errors, timeouts, invalid responses/JSON, metadata/FileStats unavailability, and unknown errors. Do not allow an exception string that is only a hash to masquerade as the cause.
- Make user-facing copy natural and explicit about outcome: temporarily deferred and retrying; output preserved; media skipped and managed output cleaned; collision safely resolved; or synchronization blocked by a path/write conflict. A successful cleanup or collision resolution must not be worded as a failed operation solely because its journal record uses `WARNING`.
- Keep the existing severity routing (`warnings` and `critical` tags), Apprise HTTP payload contract, optional-notifications behavior, per-run aggregation, and suppression of unchanged notification fingerprints unless tests demonstrate a necessary compatibility fix.
- Bound the message to the downstream chat channel's practical size. If content must be truncated, preserve group headings, media names, problem summaries, and a count of omitted items.
- Update README notification documentation to describe the user-facing format and the diagnostic-journal split.

**Regression coverage and acceptance**

- Test each renderer/grouping rule with multiple torrents, multiple files for one media, multiple issue types for one media, and deterministic ordering.
- Test title resolution and hash fallback when `action=get` fails, including HTTP 404, timeout, connection failure, and an exception whose text is only a hash.
- Test that resolved STRM collisions produce one user-facing summary per torrent/output while per-file technical diagnostics remain in the journal; unresolved collisions remain critical and clearly identify the media and conflicting paths.
- Test that successful removal/cleanup warnings are not presented as failures, while genuine write/path conflicts and fatal errors retain critical routing and useful context.
- Test unchanged-fingerprint suppression, clean-run reset, message-size limits, and existing Apprise gateway fields/tags.
- Run the full automated suite and CI. Before live acceptance, use a dry run or controlled fixtures and confirm existing STRM/NFO trees and manifests are unchanged by notification-only changes.

### Phase 19 — Reliable season and episode parsing from file paths and torrent titles

**Status: implemented in v1.4.15, published, installed, and accepted on reference MINI-Ubuntu on 2026-10-29.** See [PR #22](https://github.com/evgendman/torr2strm/pull/22) and the [v1.4.15 release](https://github.com/evgendman/torr2strm/releases/tag/v1.4.15).

**Problem**

The season/episode parser combines the file path and torrent title into one string and searches it as if both sources had the same semantics. For filenames such as `Black.Mirror.S03E01_Dub_...` and `Squid.Game.S02E01_RHS_...`, the word-boundary assertion after the episode number fails because underscore is a Python word character. The season-only fallback can then backtrack and match only `S0` inside `S03E01` or `S02E01`. Since the first match is accepted, the parser returns season 0 and never reaches the valid season marker in the torrent title.

This was confirmed on 2026-10-29 for four releases: Black Mirror S03 (6 episodes), Black Mirror S04 (6), Squid Game S02 (7), and Squid Game S03 (6). Their Jellyfin and Kodi outputs were placed in `Season 00` despite the release titles containing explicit season markers. Ordinary dotted names such as `Lucifer.S02E01.1080p...` currently parse correctly and must remain so.

**Planned behavior**

- Parse sources independently. Do not concatenate a file path and torrent title into one undifferentiated string before determining which source supplied a match.
- First parse complete season/episode coordinates from the file path. Support common separators after the episode number, including underscores, dots, and hyphens, without requiring a word boundary that rejects valid release filenames. Prevent partial-number matches and preserve safeguards against matching extra digits.
- Parse season-only markers in the file path separately, including supported English forms such as `Season 3` and Russian directory names such as `3 сезон`. A season-only pattern must not partially match the season digits of an episode token such as `S03E01`.
- Independently parse an explicit season marker from the TorrServer torrent title, including normalized forms such as `S03`, `[S03]`, and other deliberately supported title forms. Use this as a fallback when the file path does not provide a valid season, including when the episode number remains unknown. Do not allow a malformed or partial file-path match such as `S0` to suppress a valid title-level season.
- Define and test deterministic behavior when valid season evidence conflicts between a file path and the torrent title. Do not silently treat an invalid partial match as stronger evidence than a valid explicit marker.
- Keep torr2strm autonomous: all evidence must come from the TorrServer file paths and torrent title. Do not require the adapter to have produced the release, call the adapter, or add network/external metadata lookups. The adapter-normalized torrent title is a useful source when present, not a mandatory dependency.
- Keep missing-season behavior unchanged when neither source supplies a valid season: use the existing `Season 00` fallback and retain a clear warning. Do not invent season or episode numbers.
- Apply the shared parsing result consistently to Jellyfin season placement/NFO coordinates and Kodi season placement/episode basenames. Preserve the existing Jellyfin path/grouping algorithm otherwise, the Kodi tree and playback contract, manifests, and the NFO schema unless a separately justified format change is demonstrated.

**Regression coverage**

- Black Mirror S03/S04 paths with `S03E01_Dub_...` and `S04E01_...`; Squid Game S02/S03 paths with `S02E01_RHS_...` and `S03E01_RHS_...`. Assert seasons 3, 4, 2, and 3 respectively and correct episode numbers for all 25 reported episodes.
- Normalized torrent titles containing `S03`, `[S03]`, `S04`, `[S02]`, or `[S03]` still provide the correct season when a filename does not supply one.
- File paths containing Russian `N сезон` and English `Season N`; dotted filenames and the existing `Lucifer.S02E01.1080p...` control.
- Standalone season markers must not partially match episode coordinates; explicitly cover the former `S03E01` → `S0` failure, adjacent digits, unsupported/ambiguous tokens, and conflicts between valid file-level and title-level season evidence.
- Verify the inferred season is used consistently by Jellyfin and Kodi while the parser does not fabricate an episode number when only the season is known. Missing evidence must still reach `Season 00`.
- Run the full regression suite and GitHub Actions. For later deployment acceptance, inspect a dry run before any live sync; no change to MINI-Ubuntu is part of this planning task.

**Exit criteria**

- All four reported release patterns resolve to their correct seasons, and their episodes no longer fall into `Season 00`.
- A valid season in the torrent title is used when filename parsing cannot provide a valid season, without depending on the adapter or external services.
- No partial-match regressions occur for existing valid filenames and season-only fallback cases.
- Jellyfin/Kodi outputs, manifests, playback URLs, and current NFO contracts remain compatible; all regression tests and CI pass.

## 5. Explicit non-goals

- Do not redesign Jellyfin's existing path/grouping or NFO behavior as part of Kodi normalization.
- Do not add more quality-root categories: only `4K` and `1080p` exist.
- Do not infer resolution from codec/source tokens alone. Quality-root evidence must follow Phase 9's priority: usable ffprobe dimensions, an explicit structured value describing the release's actual quality, and then explicit `4K`/`2160p` markers in the torrent title or release/file paths. Import provenance or a Sonarr quality-profile label alone is not proof of the media's actual resolution.
- Do not issue any ffprobe request, call TorrServer `/ffp/`, or contact JacRed, Prowlarr, or any other external metadata source. Reuse only technical data already present in TorrServer or cached NFOs for the limited purposes described above.
- Do not create season-folder or per-episode NFO sidecars in Kodi TV output; do not alter Jellyfin's existing NFO behavior.
- Do not merge releases using approximate title similarity or invent missing provider IDs/season/episode numbers.
- Do not make Kodi output authoritative for deletion and do not implement/use `action=drop`.
- Do not include `hotcached` work in this roadmap.

## 6. Definition of done

The follow-up is complete when the independent Kodi tree groups identified releases by stable IDs; unknown items preserve their source layout; quality-root evidence follows the order of existing ffprobe dimensions, explicit structured TorrServer quality metadata, explicit `4K`/`2160p` markers in torrent/file-path release names, and finally the `1080p` default; all Kodi path components are Windows/SMB-safe, UTF-8-bounded to at most 255 bytes, and collision-safe after truncation; Kodi TV emits `tvshow.nfo` only at each identified series root and no season/episode NFOs; movie NFO behavior and Jellyfin output behavior remain intact; manifests reconcile shared folders safely; Kodi's internet scraper can identify episodes; playback works; and deletion-safety invariants remain intact.

## 7. Current status

- [x] Phase 0 — Behavior decisions finalized
- [x] Phase 1 — Torrent-level quality resolution implemented
- [x] Phase 2 — Title-free NFO contract implemented
- [x] Phase 3 — Logical identity and Kodi path planning implemented
- [x] Phase 4 — Independent Kodi tree builder implemented
- [x] Phase 5 — Manifest reconciliation and clean-rebuild path implemented
- [x] Phase 6 — Regression tests passed in GitHub Actions and on the mini-PC (32 tests)
- [x] Phase 7a — Real-player validation on the mini-PC: Windows/SMB paths and Kodi playback verified
- [x] Phase 8a — Implement the 4K title-marker fallback and Kodi TV root-only NFO policy; GitHub Actions passed (33 tests)
- [x] Phase 8b — Bound Kodi path components; 36 CI tests passed, including Windows/SMB and UTF-8 length regressions
- [x] Phase 8c — Mini-PC clean rebuild/path acceptance and scheduled-operation verification: regenerated both output trees, bounded Prestige directory to 255 UTF-8 bytes, passed both path audits, enabled timer, and confirmed first timer-triggered run completed with 98 unchanged entries
- [x] Phase 8d — Publish the formal `v1.4.7` release/tag (published 2026-10-13; mini-PC acceptance passed 2026-10-14)
- [x] Phase 9 — Implement expanded quality-root evidence precedence (v1.4.8; CI passed; v1.4.19 production synchronizations completed on reference MINI-Ubuntu using the retained precedence rules)
- [ ] Phase 10 — Deferred: add backward-compatible orchestration/check/report interface for torr2jellyfin (not part of v1.4.8 by decision)
- [x] Phase 13 — Make Apprise collision warnings actionable with release titles, affected-file counts and representative source paths (v1.4.10 published and accepted on the mini-PC 2026-10-22; see delivery-verification note below)
- [x] Phase 14 — Decouple NFO content/schema versioning from the application release version. GitHub regression tests passed; v1.4.12 controlled live sync and the subsequent no-op run passed on the mini-PC on 2026-10-23. NFO format remains v3, and no application-version-only NFO rewrites or no-op metadata churn were observed.
- [x] Phase 15 — Stabilize canonical Kodi TV series title/year using all available inventory snapshots, without changing movie naming; preserve output for in-inventory torrents with transient quality-resolution failures and distinguish recovery from true source disappearance. GitHub regressions passed in v1.4.12; on 2026-10-23 the mini-PC dry run and live migration confirmed 10 episode STRMs moved to the canonical `Widow's Bay (2026)` path with identical contents, no planned movie-path removals, and a verified Kodi manifest. A second run was idempotent.
- [x] Phase 16 — Avoid redundant `chmod` on unchanged STRM/NFO files, output roots and manifest directories; preserve modes `0666`/`0777`, add permission-mode regressions, and perform controlled no-op sync/Jellyfin watcher acceptance. CI passed. On 2026-10-23, the second live run reported `created=0 updated=0 unchanged=304 failed=1`; 3,401 filesystem objects showed no path, mode, `mtime`, or `ctime` changes. Jellyfin logs for 12:10–12:39 showed only periodic Webhook notifier completions in the filtered output; the dashboard showed a full-library scan about four hours earlier, lasting about one minute. Accepted for the tested scenarios; periodic Webhook messages do not prove repeated media additions or a full-library scan.
- [x] Phase 17 — Implemented and published in v1.4.14; installed and accepted on reference MINI-Ubuntu on 2026-10-27. The fully missing-category/prior-manifest branch was not exercised by the available live inventory and remains regression-tested. Subsequent v1.4.19 production runs and two timer-triggered cycles completed successfully; the old note that another scheduled run was pending is superseded.
- [x] Phase 18 — Implemented in v1.4.13 and carried forward into installed v1.4.14. Apprise warning/critical routing was previously delivery-tested on the reference mini-PC on 2026-10-22; this upgrade preserved the existing notification configuration and state.
- [x] Phase 19 — Implemented and accepted in v1.4.15 on reference MINI-Ubuntu (2026-10-29). CI passed all 59 tests; the full dry-run and controlled live sync both passed. Live result: `torrents=635 quality_ready=635 quality_unresolved=0 created=0 updated=15 unchanged=1255 failed=0` in 311.28 seconds. The validator confirmed the corrected Black Mirror, Squid Game, and The Witcher season paths in both outputs, with no target `Season 00` paths; Kodi X-Files S03 and The Umbrella Academy S03 episode numbering also passed.
- [x] Phase 11 — Isolate temporary per-torrent metadata/FileStats failures while preserving existing output trees and synchronizing healthy torrents (implemented in v1.4.8 and carried through v1.4.19; CI/regression coverage passed and production synchronization accepted. Fault injection of a real production per-torrent failure was not part of the v1.4.19 live acceptance.)
- [x] Phase 12 — Resolve Jellyfin STRM filename collisions without redesigning its directory tree (v1.4.9 implementation, CI and mini-PC acceptance completed 2026-10-22)
- [x] Phase 20 — Cache immutable FileStats and reduce repeat TorrServer detail requests (implemented in v1.4.16; published; deployed and production-verified as part of v1.4.19).
- [x] Phase 21 — Limit only torrents missing valid FileStats (v1.4.18; preserved in v1.4.19, with the rotating cursor policy subsequently superseded by Phase 23).
- [x] Phase 22 — Bounded three-attempt FileStats verification and terminal exclusion (v1.4.18; retained and regression-tested in v1.4.19).
- [x] Phase 23 — Action-list-order missing-FileStats queue, explicit batch limit 75, legacy cursor removal, and Apprise warning/warning/critical dispatch coverage (v1.4.19; stable release, production deployment and two timer-triggered runs accepted 2026-12-11).

The v1.4.9 release is published and the collision fix is accepted on the reference mini-PC. v1.4.10 is also installed and was accepted on 2026-10-22. At that acceptance point, the live sync completed (`torrents=153 quality_ready=152 quality_unresolved=1 created=0 updated=154 unchanged=150 failed=1`); the one skipped item was the known Blu-ray ISO with no video files. The follow-up dry run reported `created=0 updated=0 unchanged=304 failed=1`, with no unresolved STRM collision, and the timer-triggered service run succeeded. On 2026-10-23, a later no-op run reported `torrents=153 quality_ready=152 quality_unresolved=1 created=0 updated=0 unchanged=304 failed=1`. Despite no STRM/NFO content updates (`mtime` remained older), sampled existing series/season directories and NFO files showed `ctime` changes clustered around that run, consistent with redundant `chmod` calls. Release v1.4.11 is published. GitHub Actions passed compilation and the full test suite, including regressions for Phases 14–16. v1.4.11 was superseded without live use by the accepted v1.4.12 correction on 2026-10-23. Current deployment and timer state are recorded in `project/CURRENT_STATE.md`. The service's configured TorrServer API is `127.0.0.1:8092`; a separate process also listens on 8097. Phase 12 preserves the existing Jellyfin directory-building behavior and changes only filenames when destination paths collide. Phase 10 remains intentionally deferred and is not a dependency of standalone torr2strm. Existing CLI, TOML configuration semantics, systemd oneshot service and timer remain available.


## 8. Collision-safe Jellyfin filenames (v1.4.9)

**Status: completed and accepted on the reference mini-PC on 2026-10-22.** CI passed (41 tests); the installed release passed compile/version/source checks, the initial dry run and live sync, a repeat dry run, and a timer-triggered service run.

### Decision

Do not redesign the existing Jellyfin TV folder-building algorithm in this change. Files that the current implementation places under Season NN remain there. The importer does not inspect DVD/Blu-ray navigation structures, infer episode identities, or try to repair the releaser's layout.

### Behavior

- Plan all per-torrent STRM destinations before writing any STRM/NFO, so a collision cannot be resolved by keeping the first file and silently skipping later files.
- If multiple files map to the same destination, add a deterministic identity suffix to every participant: short torrent hash plus the exact TorrServer file_id (the ID used in /play/{hash}/{file_id}, not the zero-based Elementum oindex).
- Re-check the complete planned destination set. If a collision remains, extend the hash portion to the full torrent hash while retaining the TorrServer file ID.
- Keep the final .strm basename at or below 255 UTF-8 bytes. Truncate only the readable source-name portion on UTF-8 boundaries when required; retain the stable identity suffix and preserve the source extension where possible. Paired .nfo names follow the resolved STRM basename.
- Leave all ordinary non-colliding Jellyfin filenames unchanged. Keep manifest schema v5 and NFO format v3; no clean rebuild or schema migration is required.
- If an impossible residual collision remains after the full-hash pass, fail the affected torrent visibly rather than omit a video file or write a misleading manifest.

### Regression and mini-PC acceptance

- Include a Lexx-like multi-DVD fixture with repeated VTS_01_0.VOB / VTS_01_1.VOB names under different DVD directories and a non-colliding control file.
- Assert that every playable input file has exactly one stable STRM and paired NFO, every STRM URL uses the corresponding TorrServer file_id, manifest records preserve every source_path, ordinary names remain unchanged, no component exceeds 255 bytes, and a repeated sync leaves paths unchanged.
- [x] On the mini-PC (2026-10-22): installed v1.4.9 with configuration, output roots and manifests preserved; compile and 41 tests passed; dry-run showed collision resolution and no unresolved-collision guard errors; real sync completed; all 22 colliding Lexx STRM entries exist with unique filenames; a subsequent dry run reported 304 unchanged outputs; timer-triggered service run completed successfully and `torr2strm.timer` was restored to `active`/`enabled`.

## 9. Informative Apprise collision summaries (v1.4.10)

**Status: accepted on the reference mini-PC on 2026-10-22.**

**Reason**

The first live Apprise delivery on the mini-PC contained 22 `STRM_COLLISION_RESOLVED` warning bullets for the Lexx multi-DVD release, but those technical records did not include its release title. The separate `QUALITY_SKIP` critical message was easier to act on because it already contained the title.

**Behavior**

- Emit one `STRM_COLLISION_SUMMARY` warning for each torrent/output whose collision planner resolved one or more destination collisions. Include the release title, full torrent hash, affected-file count, count using short-hash suffixes, count escalated to the full hash, and representative source paths/file IDs.
- Retain the existing per-file `STRM_COLLISION_RESOLVED` and `STRM_COLLISION_HASH_EXTENDED` warnings in the local journal so troubleshooting still has exact source and suffix detail.
- Exclude those repetitive per-file records from Apprise aggregation when the summary is available; do not lose detailed diagnostics from systemd/journal logs.
- Include the release title in `STRM_COLLISION_UNRESOLVED` critical logs as well.
- Add regressions that verify the summary derives from real collision planning, carries the release title and example paths, and is what Apprise receives instead of 22 separate resolution bullets.
- Keep notification fingerprint suppression, warning/error tags and the HTTP gateway contract unchanged. No media-tree, manifest or NFO schema change is required.

**Acceptance**

- [x] CI passed all 41 tests, and the official v1.4.10 release archive plus SHA256SUMS were published on 2026-10-22.
- [x] On the mini-PC, the v1.4.10 dry run emitted the title-bearing `STRM_COLLISION_SUMMARY` for Lexx with 22 affected files and representative source paths; the detailed 22 per-file entries remained in the local log.
- [x] A direct test through the same Apprise gateway/config and `warnings` tag reached Telegram. The run log also recorded `APPRISE_SENT tag=warnings status=200`. The specific collision-summary message was not visually confirmed in Telegram during this check; the user accepted v1.4.10 and chose to proceed.
- [x] Notification fingerprint suppression remains configured as before; no notification config or state was reset as part of this release.

### Follow-up discovered during v1.4.10 acceptance

The post-install dry run returned `created=0 updated=152 unchanged=152 failed=1` and logged `NFO_UPDATE` for 152 items because the generated-file header embedded application `VERSION`. In candidate v1.4.11, generated NFO headers omit that software version; the comparator also treats the legacy version token as non-semantic while preserving comparison of actual content and `NFO_FORMAT_VERSION`. Automated regression tests cover both an app-only bump and an intentional NFO format-version change; CI passed. Controlled reference mini-PC acceptance is pending.

## 10. v1.4.14 reference deployment acceptance — 2026-10-27

- [x] Installed the official v1.4.14 release on MINI-Ubuntu; verified the official archive checksum, `--version`, source-file equality, compilation, and all 56 regression tests. Preserved `/etc/torr2strm/config.toml`, both manifests, and both output roots.
- [x] Installed-code dry run and first live sync completed successfully. Both reported `torrents=397 quality_ready=397 quality_unresolved=0 created=0 updated=0 unchanged=794 failed=0`; the live service returned exit status 0. A category fallback from `action=list` was observed during the dry run. The fully missing category with a trusted previous manifest fallback/defer path was not exercised by current inventory and remains regression-tested.
- [x] Reviewed the timer evidence. `NEXT=-` and `NextElapseUSecMonotonic=infinity` were observed while the Type=oneshot service was still in `activating` state; no post-completion snapshot of the old timer was captured, so a re-arming defect was not established. Restored the monotonic schedule (`OnBootSec=2min`, `OnUnitActiveSec=5min`) with a 15-second random delay and one-second accuracy on both the repository template and reference host. `systemd-analyze verify` passed.
- [x] Applied and verified the monotonic timer restoration on MINI-Ubuntu. The service completed at 22:42:57 +05 with exit status 0; `torr2strm.timer` was active/enabled and the next trigger was scheduled for 22:45:20 +05.
- The timer-template reversion is merged on main and the original monotonic schedule is restored on MINI-Ubuntu. The published v1.4.14 tag/archive already contains this timer schedule; no new application release is needed to restore it on the host. This is an operational scheduling choice, not a confirmed fix for a proven defect. No Python app version, manifest schema v5, or NFO format v3 change is made.

## 11. Season and episode parser reliability — Phase 19 (v1.4.15, released and accepted 2026-10-29)

The implementation is published and installed on reference MINI-Ubuntu. Automated CI, the full reference-host dry-run, the controlled live sync, and explicit post-sync path/episode validation passed. The live sync exited successfully after 311.28 seconds with zero failed torrents.

### Evidence

- The installed parser's coordinate function combines `file.path` and `snap.title` into one string, then tests regular expressions over the combined text. The file path occurs first, so a bad match in the filename can prevent a valid season marker in the TorrServer title from being considered.
- The current full-coordinate pattern requires a word boundary after the episode digits. This rejects valid patterns where the digits are followed by underscore, for example `S03E01_Dub_...` and `S02E01_RHS_...`.
- The season-only fallback `S(\d{1,2})(?!\s*E\d)` can backtrack and accept only the first digit of the season, producing season 0 from `S03E01` or `S02E01`.
- On 2026-10-29, local logs showed `SEASON_FALLBACK ... season=00` for 6 Black Mirror S03 files, 6 Black Mirror S04 files, 7 Squid Game S02 files, and 6 Squid Game S03 files. Corresponding `CREATE` records showed their Jellyfin and Kodi outputs under `Season 00`.
- A dotted control filename, `Lucifer.S02E01.1080p.WEB-DL.5xRus.Eng.mkv`, parsed as season 2, episode 1 and must remain valid.

### Implementation decision to preserve

The torrent title is an independent fallback source, not a replacement for filename parsing and not an adapter dependency. Parse each source separately. Prefer complete, valid episode coordinates from the file path. If the path has an explicit season but no episode, keep that season and leave the episode unknown; do not combine it with a title-level episode number. Only when the path provides no valid season may complete coordinates or a season marker from the TorrServer title be used. Recognize underscore-delimited coordinates such as `S03E01_Dub` and `S02E01_RHS`, reject partial digit matches such as `S0`, and keep deterministic precedence when valid evidence conflicts. If neither source gives a valid season, retain the existing `Season 00` fallback.

### Acceptance constraints

- Add regressions for underscore-delimited coordinates, partial/adjacent digits, valid dotted controls, title-only season fallback, path/title conflicts, and path season-only cases. Verify season/episode extraction itself as well as the planned paths and Jellyfin NFO coordinates/Kodi episode names.
- Keep all parsing local to TorrServer-provided title/path data. Do not add dependencies on the adapter, tracker names, remote metadata providers, or new HTTP calls.
- Preserve current missing-season semantics, the Jellyfin grouping algorithm, Kodi/Elementum playback contract, manifest behavior, and NFO format unless testing establishes a separate necessary change.
- The v1.4.15 full dry-run on MINI-Ubuntu completed without writing output files or manifests, but it did not report planned Jellyfin removals. The code path logs Jellyfin STRM/NFO removals only when not in dry-run mode, so the output did not expose those planned operations for review. This is a known dry-run observability gap; it does not invalidate the parser checks, but leaves the Jellyfin removal plan less complete than the Kodi plan.
- Live deployment acceptance was completed on 2026-10-29: the controlled sync returned exit status 0 and `failed=0`; both output manifests and the corrected season paths passed post-sync validation. A separate second no-op/idempotency run has not been included in this acceptance record.

### Post-release follow-up — expose planned Jellyfin removals in dry-run (non-blocking for v1.4.15)

During the full reference-host dry-run on 2026-10-29, the Kodi reconciler logged its planned removal of old managed STRM paths, while the Jellyfin reconciler did not log planned STRM/NFO removals because those log statements are currently inside the non-dry-run branch.

- [ ] Improve dry-run logging so it reports the Jellyfin STRM and NFO removals that a live sync would perform, without performing those removals.
- [ ] Add regression tests asserting that dry-run emits the planned Jellyfin removal events and does not mutate files or manifests.
- [ ] Use the complete dry-run plan (including removals for both outputs) as a pre-live review artifact for a future release that needs the improved auditability.

This follow-up is intentionally **non-blocking for v1.4.15**: the released v1.4.15 passed CI and the full reference-host dry-run, the parser/path results were reviewed, and the dry-run did not write output trees or manifests. Complete Jellyfin removal visibility before a future release that needs the improved auditability; do not silently present the current dry-run log as a complete inventory of planned Jellyfin operations.


## Phase 20 — Reduce redundant TorrServer detail requests and cache immutable FileStats (v1.4.16)

**Status: implemented in v1.4.16, published on 2026-10-30, and carried forward into v1.4.18/v1.4.19.** The copy-based integrity acceptance and cache warm-up were completed during Phase 20; the same implementation is now installed and exercised by successful production runs on reference MINI-Ubuntu under v1.4.19. This phase responds to the 2026-10-29 reference-host run, which processed 635 torrents in 311.28 seconds, and the five-minute service cadence. The goal is to prevent a growing library of unchanged torrents from spending most of each synchronization interval on repeated detail retrieval.

### Problem and code findings

- `SyncCoordinator._get_snapshot_list()` first calls TorrServer `action=list`. The prior code recognized FileStats only when nested under `data.TorrServer`; it did not parse top-level `file_stats` returned by TorrServer's `TorrentStatus`.
- TorrServer MatriX.145 creates FileStats in `Torrent.Status()` whenever metainfo is loaded. Its `action=list` response therefore already contains the full file inventory for loaded torrents. A separate `action=get` in this case retrieves the same status unnecessarily.
- DB-only TorrServer records may have no FileStats in `action=list`. The previous implementation could then call `action=get`, trigger metadata loading through `/playlist`, and poll `action=get` until FileStats appeared. Previously processed torrents could repeat this work on later runs because the full source file inventory was not independently persisted.
- A BitTorrent infohash identifies metainfo. For a stable infohash, file IDs, paths, sizes and FileStats order are stable. Mutable TorrServer fields (title, category, custom `data` including IDs/quality metadata, and magnet) must still be read from the current inventory each run.
- Output manifests are not a sufficient complete source cache: each output records only the files materialized into its own tree, which may omit non-video files and the original complete FileStats order required by Elementum `oindex`.

### Agreed implementation

1. Prefer all usable information already returned by `action=list`: the existing embedded `data.TorrServer` form first, then top-level `file_stats`. A valid top-level list item must not cause another `action=get`.
2. Add a separate persistent source cache at `/var/lib/torr2strm/source_cache.json`, configurable through `[sync].source_cache_path`. Cache only the complete validated FileStats inventory (file ID, relative path, length, original order), keyed by the full infohash and scoped to the configured TorrServer URL. Do not treat cached title/category/custom metadata as authoritative.
3. When `action=list` omits FileStats for a previously processed infohash, reconstruct the current snapshot by combining the current list item's mutable fields with cached file inventory. A cache hit avoids `action=get`, `/playlist`, and metadata polling.
4. Retain the existing `action=get` → `/playlist` → refreshed `action=get` fallback for new torrents, invalid/missing cache entries, malformed list metadata, and cache misses. Cache full FileStats only after successful validation.
5. Treat the cache as a disposable optimization, never as source of truth for membership or mutable metadata. On a successfully retrieved complete inventory, prune entries only for hashes confirmed absent; retain cache entries for listed-but-deferred torrents. A failed inventory request must not prune the cache.
6. A corrupt, obsolete, or server-mismatched cache degrades to a cache miss and rebuilds from TorrServer without deleting managed output. Cache-write failure is logged but does not fail an otherwise valid sync.
7. Add per-run source diagnostics to `DONE`: list/get/playlist/poll counts, cache hits/misses, and list snapshots obtained from embedded or top-level FileStats. Do not log metadata payloads or full file inventories.
8. Preserve category fallback/defer semantics, quality/NFO resolution, Jellyfin and Kodi output contracts, STRM/NFO self-repair, source-disappearance cleanup, and opt-in Jellyfin reverse deletion via `action=rem`. Never use `action=drop`.

### Current v1.4.16 implementation

- [x] Add top-level list FileStats parsing and avoid detail calls when the list item already has a valid inventory.
- [x] Add versioned, SHA-256-validated source cache with full infohash keys and TorrServer URL scope.
- [x] Refresh mutable metadata from the current list item on cache hits.
- [x] Keep cache entries for listed-but-deferred torrents and prune only after a successful list confirms disappearance.
- [x] Add cache configuration, systemd state directory, and source-request/cache counters.
- [x] Add a whole-inventory projection signature and FAST_PATH guarded by output manifest and managed-file integrity checks.
- [x] Validate shared tvshow.nfo content hashes and reject symlinked managed output paths before using FAST_PATH.
- [x] Add regressions for direct list FileStats, cache reuse with changed mutable metadata, invalid-cache recovery, disappearance pruning, fast-path entry, STRM repair, tvshow.nfo repair, and persisted NFO hashes when version-only headers are intentionally preserved.
- [x] Ensure manifest NFO hashes describe the actual bytes retained on disk when `_write_nfo()` skips a version-only header rewrite; cover Jellyfin and Kodi item/shared NFO paths.
- [x] GitHub Actions CI passed on 2026-10-30: Python compileall and all 66 regression tests passed.

### Regression coverage and acceptance

- A top-level `action=list` item containing FileStats produces a complete snapshot with zero `action=get` calls and preserves source FileStats order.
- A first DB-only/minimal-list run fetches details once and writes a complete cache; the next run uses that cache without `action=get`, `/playlist`, or polling.
- A cache hit still observes changed title, category and custom metadata from `action=list`; cached mutable metadata must never override current fields.
- An unchanged complete inventory plus intact manifests/STRM/NFO files skips quality resolution and output planning; missing/modified outputs, shared tvshow.nfo drift, manifest mismatch, symlinked managed paths, or changed inventory force full reconciliation.
- Invalid cache version, malformed file rows, checksum mismatch, or cache bound to another TorrServer URL falls back to the established detail-fetch path.
- A cache entry is retained when a still-listed torrent is deferred, and removed only after a successful inventory confirms source disappearance. Global list failure must preserve the cache and all prior output manifests.
- Existing category-defer, missing-output repair, source-disappearance cleanup, Jellyfin reverse-delete, Kodi read-only, and repeated-run idempotency regressions continue to pass.

### Exit criteria

- [x] Python compilation and the complete automated regression suite pass in GitHub Actions (66 tests passed on 2026-10-30).
- [x] Manifest schema v5 and NFO format v3 remain compatible; no migration or clean rebuild is required.
- [x] On MINI-Ubuntu, dry-run and isolated cache warm-up runs report source-request counters. A second cache-warmed run eliminates all `action=get`, `/playlist`, and metadata-poll requests for the 635-entry inventory.
- [x] A copy of the existing production output trees was reconciled with no STRM/NFO content, path, mtime, or permission changes. Only the two manifests received the expected integrity-hash additions; the next run entered `FAST_PATH=true`.
- [x] Self-repair was exercised by deleting a managed STRM and modifying a shared tvshow.nfo; full reconciliation repaired both, and the next run returned to the fast path.
- [x] Source-disappearance cleanup and opt-in Jellyfin reverse deletion remain covered by passing regression tests (`test_source_cache_prunes_only_after_confirmed_inventory_disappearance`, `test_jellyfin_reverse_delete_is_authoritative_and_kodi_is_skipped`).
- [x] Publish v1.4.16 on 2026-10-30. Its FileStats cache implementation was subsequently deployed and its production behavior verified as part of the stable v1.4.19 installation and three successful production runs; no standalone deployment of the superseded v1.4.16 package was needed.





## Phase 21 — Limit only torrents that still need FileStats acquisition (v1.4.18)

**Status: stable v1.4.18 release published on 2026-12-10 and superseded operationally by v1.4.19.** The missing-FileStats-only cap is retained in v1.4.19; its persistent cursor policy is deliberately superseded by Phase 23. The timer is now enabled and active on reference MINI-Ubuntu after separate approval and two successful scheduled v1.4.19 runs. The branch was created directly from tag `v1.4.16` (commit `1a127cc96a4916d843c2dbae2ff9447a1ce3c03d`). This corrects the withdrawn v1.4.17 implementation, which limited the complete inventory.

### Implemented behavior

1. Request the complete TorrServer `action=list` inventory on every service run. The full list remains authoritative for source membership and confirmed-disappearance cleanup.
2. A torrent has usable FileStats when a complete, validated inventory is available in the current `action=list` item or the persistent local source cache.
3. Process all cache hits and all valid list-embedded FileStats without a per-run count limit. A valid list response does not trigger a redundant `action=get` or `/playlist` request.
4. Apply `[sync].max_torrents_missing_filestats_per_run` only to hashes missing valid FileStats from both sources. Default: 50; zero disables the cap.
5. Rotate fairly within only the missing-FileStats queue using the persisted `filestats_cursor`; cap-deferred entries are preserved for later runs and do not consume verification attempts.
6. Keep existing managed outputs for still-listed cap-deferred and terminal items. Clean up only when a successfully fetched full inventory confirms source disappearance.
7. Save the cursor and retry-state fields additively in source-cache v1, preserving existing cache records; manifest schema v5 and NFO format v3 remain unchanged.

### Regression requirements covered

- A warmed inventory of 60 torrents is processed in one run with a configured cap of one and zero detail requests.
- Mixed cache-hit, list-embedded and missing-FileStats entries prove only the last group consumes slots.
- A missing-only queue rotates across hashes that remain unavailable, so one failure does not starve other candidates.
- Config validation, unlimited mode, cache compatibility, still-listed output preservation and confirmed-disappearance cleanup remain covered by the suite.

## Phase 22 — Bounded retries and terminal failure for unavailable FileStats (v1.4.18)

**Status: implemented and released in v1.4.18, retained in v1.4.19, and deployed on reference MINI-Ubuntu.** The normal production runs did not encounter a per-torrent FileStats failure; retry-wait, terminal exclusion, and notification escalation are covered by regression tests. The timer is enabled and active. The retry state is deliberately separate from the cached FileStats inventory: an infohash can have retry/terminal state without having usable FileStats.

### Implemented behavior

1. Persist per-infohash `attempt_count`, `status` and the last failure reason in the source cache.
2. Count a completed unsuccessful FileStats acquisition window once, regardless of how many `action=get` polls occurred within it. A process interruption does not write an attempt.
3. First and second failed windows persist `retry_wait` for the next run. The third sets terminal `failed`.
4. Network/connectivity, authentication, rate-limit, API/service-wide failures do not consume per-torrent attempts. A listed hash that receives HTTP 404 from exact-hash `action=get` is counted as a failed per-hash check.
5. Terminal hashes are excluded from automatic detail retrieval and the Phase 21 cap. Existing managed output remains in place while the hash remains in a successful full inventory.
6. Valid FileStats from a later current list item/cache recovery clears retry/terminal state. A successful full inventory that no longer contains the hash prunes its state.
7. Retry state is written with the existing atomic source-cache update. A corrupt/mismatched cache continues to degrade to the existing safe cache-rebuild path.

### Regression requirements covered

- Three separate completed failure windows transition from `retry_wait` to terminal `failed`.
- Repeated polls increment only once per completed window.
- A service error during a metadata wait does not consume an attempt.
- A terminal hash is not queried on the next run and does not occupy a slot needed by a healthy torrent.
- Source-cache compatibility, state persistence and recovery paths are exercised.



## Phase 23 — Action-list-order FileStats queue and explicit batch configuration (v1.4.19)

**Status: complete. Stable v1.4.19 was published on 2026-12-11, installed on reference MINI-Ubuntu, and accepted in one controlled production run plus two timer-triggered runs.** PR CI, main CI, and the release workflow passed. The 75-test suite and compilation passed on the reference host before installation. This phase supersedes the persistent cursor behavior introduced in Phase 21. The cursor was unnecessary for successful acquisitions and could postpone a retry despite the retry state promising the next run.

### Agreed behavior

1. Remove `filestats_cursor` from runtime state, source-cache serialization, batch selection, diagnostics and tests.
2. Select up to `[sync].max_torrents_missing_filestats_per_run` eligible entries in their current TorrServer `action=list` order. Do not sort by hash and do not persist a rotating pointer.
3. A successful acquisition is saved into the source cache and therefore leaves the missing-FileStats queue on the next run. A completed unsuccessful acquisition remains eligible at the start of the next run and is retried immediately. The third completed per-torrent failure remains terminal and is excluded from subsequent batches.
4. Keep service-wide API/network errors outside the per-torrent attempt count. Cap-deferred entries do not consume verification attempts.
5. Keep source-cache version 1 and the existing verification state. Ignore the obsolete cursor field when loading v1.4.18 cache files and omit it on the next cache write.
6. Make the batch size explicit in the shipped and production TOML configuration. Set `max_torrents_missing_filestats_per_run = 75`; keep `0` as unlimited.
7. Verify Apprise dispatch: the first two unsuccessful windows produce warning notifications; the third produces a critical notification. Preserve the existing fingerprint suppression behavior.

### Regression requirements

- First-batch selection follows action=list order even when infohash lexical order differs.
- An unsuccessful first candidate is retried in the very next run; after the third failure it no longer blocks the following candidate.
- Legacy source-cache v1 files containing a cursor load without using it, and the next saved cache contains no cursor.
- The example configuration is explicit and the loader fallback is also 75.
- Apprise is called for verification attempts 1, 2 and 3 with warning, warning and critical tags respectively.

### Phase 23 reference-host acceptance — 2026-12-11

- [x] Official v1.4.19 archive checksum, compilation and all 75 tests verified before installation. GitHub PR CI, main CI and release workflow passed; stable tag/release v1.4.19 published.
- [x] Installed version verified as 1.4.19. The production config explicitly set max_torrents_missing_filestats_per_run = 75. Existing FileStats cache, both output roots and manifests were preserved during installation; the legacy filestats_cursor field was removed when the new code first loaded the source cache.
- [x] Controlled dry run completed in 184.88 seconds. It saw 3669 inventory entries, selected all 75 available slots for missing FileStats, and deferred 763 entries by cap. All 75 selected acquisitions returned METADATA_READY; no per-torrent verification failure was recorded.
- [x] First ordinary production run completed successfully in 179.05 seconds. The 75 selected acquisitions succeeded; both output manifests and source cache were updated.
- [x] Timer enabled and first automatic run completed successfully (11:57:19–12:00:53 +05; application elapsed 213.60 seconds). A further scheduled run started at 12:02:27 and completed at 12:05:41 +05 (193.83 seconds). Both selected 75 missing-FileStats items, all 75 reached METADATA_READY, both manifests and the source cache were updated, and systemd reported Result=success / ExecMainStatus=0.
- [x] After the second timer run, torr2strm.timer remained enabled/active and torr2strm.service was inactive/dead with Result=success. Its next monotonic timer trigger was correctly scheduled after service completion.
- [x] The same five no-playable-video QUALITY_SKIP records appeared in each real run. These are deterministic media-inventory skips, not FileStats acquisition failures; no retry-wait, per-torrent deferred error, or terminal FileStats verification was observed in these runs.
- [x] Manifest schema v5, NFO format v3 and source-cache v1 were preserved. No clean rebuild, output-root deletion or schema migration was required.


## Phase 24 — Reuse immutable FileStats from arr2torr SQLite (v1.4.20)

**Status: complete. Stable v1.4.20 was published on 2026-12-14 after PR #27 was merged; tag target `c403c1c99b625c2edeea6f91947010ecc92e55bd`. Main CI and the release workflow passed, and the archive plus SHA256SUMS are attached.** The agreed objective is to let torr2strm reuse the validated file inventory already captured by arr2torr, avoiding repeated TorrServer metadata activation for DB-only torrents. This phase changes only torr2strm; the arr2torr schema and runtime behavior are not modified.

### Problem and existing contracts

- arr2torr stores exact, ordered TorrServer FileStats in the shared SQLite table torrent_file_stats. Its current schema version is 1; the record contains hash, schema_version, files_json, files_sha256 and captured_at.
- files_json is a compact JSON array of {id, path, length} objects. Array position is the original zero-based TorrServer FileStats order used by Kodi/Elementum oindex.
- arr2torr calculates SHA-256 over the exact UTF-8 bytes of the stored files_json. No new table, API, export file or arr2torr migration is required.
- torr2strm v1.4.19 already prefers FileStats embedded in current action=list and maintains its own versioned source_cache.json. Only a torrent missing a valid inventory from both sources needs an additional lookup before the expensive TorrServer action=get /playlist path.

### Agreed behavior

1. Add an optional [arr2torr].database_path setting. An omitted or empty path disables the integration and preserves the existing standalone behavior. The reference-host path is /var/lib/torr-arr-importer/state.db.
2. Open the database using SQLite read-only URI mode and PRAGMA query_only=ON. Use short bounded SQLite waits. Do not initialize, migrate, checkpoint, write, delete, lock administratively, or otherwise mutate arr2torr state.
3. Preserve the source priority:
   - valid embedded FileStats in the current TorrServer action=list item;
   - valid top-level FileStats in the current action=list item;
   - valid local torr2strm source-cache entry;
   - valid matching row in arr2torr torrent_file_stats;
   - existing TorrServer action=get → /playlist → refreshed action=get fallback.
4. Query arr2torr only for a hash still present in the successful current TorrServer inventory and missing valid FileStats from the preceding sources. arr2torr database membership must never establish torrent membership or resurrect a torrent.
5. Validate the returned row before use: exact hash, supported FileStats schema version 1, well-formed non-empty JSON array, SHA-256 over the exact stored JSON text, positive unique file IDs, safe unique relative paths, and non-negative integer lengths. Preserve array order without sorting.
6. Build the ordinary TorrentSnapshot using mutable title, category, custom metadata, IDs and magnet from the current action=list item. arr2torr supplies only immutable FileStats; it is not a metadata source.
7. After a successful arr2torr hit, write the inventory through the existing source_cache.json path and format. The next run should use the local cache without consulting either SQLite or TorrServer detail endpoints.
8. Missing rows, invalid rows, unsupported schema versions, inaccessible databases, SQLite busy/errors and read-only/WAL access failures must fall back to the existing TorrServer path. SQLite errors do not themselves count as a FileStats verification attempt. Never delete or alter the database to recover.
9. Add source diagnostics: arr2torr_db_hits, arr2torr_db_misses, arr2torr_db_invalid, and arr2torr_db_errors. Do not log full file inventories or mutable payloads.
10. Keep the existing source-cache v1, manifest v5, NFO v3, TorrServer membership/disappearance rules, output behavior, and reverse-deletion contract unchanged.

### Implementation tasks

- [x] Add optional configuration parsing and a read-only SQLite reader for the arr2torr v1 FileStats contract.
- [x] Add checksum, schema-version, hash, file-ID, path, length and source-order validation.
- [x] Insert arr2torr lookup after current list FileStats and local source-cache lookup, before the TorrServer detail fallback.
- [x] Persist successful shared-database hits through the existing local source cache.
- [x] Add per-run hit/miss/invalid/error counters and structured fallback diagnostics.
- [x] Add automated tests for successful reuse, local-cache warm-up, read-only access, source precedence, missing row, invalid checksum, unsupported schema, database-unavailable fallback and the no-resurrection membership boundary.
- [x] Complete code review and GitHub Actions CI on Python 3.13; local Python 3.14 compilation and all 83 tests also pass.
- [x] Install v1.4.20 on reference MINI-Ubuntu and configure the optional read-only arr2torr DB path. The installed `/opt/torr2strm/torr2strm.py` has the same Git blob as the reviewed v1.4.20 branch source; the existing arr2torr database and schema were not modified.
- [x] Complete read-only reference-host preflight against the actual arr2torr database and one eligible live TorrServer inventory item (2026-12-14): query_only=1, 94 rows, schema version 1, sample checksum/structure valid, one real current TorrServer item materialized from SQLite, with zero action=get and /playlist calls.
- [x] Complete live production acceptance during the 2026-12-14 stress test: multiple new hashes entered through the normal Arr workflow; successful FileStats were imported and consumed by torr2strm; SQLite hits warmed the local cache; the representative run required zero `action=get`, `/playlist` or metadata-poll requests.
- [x] Verify the steady-state path: the next unchanged-inventory run entered `FAST_PATH=true` with 4458 cache hits, zero cache misses, zero TorrServer detail requests, and zero arr2torr SQLite hits/errors. The timer remained enabled/active.
- [x] Automated regressions cover missing/invalid-row fallback, incompatible schema, unavailable DB, source precedence, and no-resurrection membership behavior. Live fallback faults were not injected into the production database.
- [x] Publish stable v1.4.20 through the documented main-branch workflow after merging PR #27. The `v1.4.20` tag, archive and SHA256SUMS were verified on 2026-12-14.

### Exit criteria

- A listed hash present only in arr2torr SQLite is materialized without TorrServer action=get or /playlist.
- Its resulting FileStats preserve every file ID, path, length and original array order, including non-video entries.
- Current TorrServer title/category/custom metadata remain authoritative even when different from the values associated with the Arr history record.
- A successful lookup warms local source_cache.json; the next run is independent of arr2torr and has zero additional detail requests for that hash.
- Missing/corrupt/incompatible/unavailable SQLite data safely falls back to TorrServer and does not change existing verification/retry semantics.
- The arr2torr database bytes and schema remain unchanged; no arr2torr code, schema, timer, or configuration is modified.
- All existing and new tests pass. Manifest v5, NFO v3 and source-cache v1 remain unchanged.


## Phase 25 — Persist terminal skips for torrents without playable video (implemented in stable v1.4.22)

**Status: implemented and published in stable v1.4.22, installed on reference MINI-Ubuntu on 2026-12-14.** The original standalone v1.4.21 target was superseded by the combined v1.4.22 delivery. Local compilation and all 105 tests passed; GitHub PR #28 CI passed on 2026-12-14 using Python 3.13. The live v1.4.22 rollout includes Phase 25. This phase removes repeated file-type classification and repeated error reporting for torrents whose complete, validated FileStats inventory contains no file matching the configured `[sync].video_extensions`. This is a deterministic property of the torrent's metainfo, not a transient media-probing failure. The terminal result is scoped to the exact infohash and the current video-classification policy.

### Problem and current behavior

- `SyncCoordinator.run()` calls `_collect_required_files(snapshot)` for every torrent during a full reconciliation. That method scans the torrent's FileStats and returns an empty set when none of the file paths has a supported video extension.
- The caller previously added such a hash only to the in-memory `permanent_skip_hashes` set and emitted `QUALITY_SKIP reason=no_playable_video_files`. The set disappeared when the process exited, so the same classification and error-level event could repeat on a later full reconciliation.
- This is not necessarily repeated on every five-minute timer tick: when the inventory projection and managed outputs are unchanged, the guarded `FAST_PATH` returns before the quality loop. The redundant work appears when a full reconciliation is triggered, for example by an inventory change elsewhere.
- A torrent's complete metainfo is identified by its infohash. If its validated FileStats contain no supported video file, additional peers or repeated TorrServer requests cannot make a playable video file appear in that same torrent. An alternate release has a different infohash and must be classified independently.
- The current terminal decision is correct within one run, but it is not persisted across runs. Its log severity and contribution to `quality_unresolved`/`failed` also blur a deterministic skip with a recoverable processing failure.

### Agreed behavior

1. **Terminal decision requires complete, validated FileStats.** Only classify a torrent as `no_playable_video_files` after torr2strm has a complete, validated, non-empty file inventory from an allowed source: current TorrServer `action=list`, local source cache, arr2torr SQLite, or the established TorrServer detail fallback. Missing, empty, malformed, incomplete or deferred FileStats must never be treated as proof that no video exists.
2. **Scope state to one infohash.** Persist the terminal decision by canonical full infohash. Never key by title, media identity, Radarr/Sonarr ID, or output directory. A blocklisted or alternate release is evaluated independently because it has another infohash.
3. **Persist in the existing source cache.** Add an optional top-level `quality_terminal_skips` map to `source_cache.json`, keyed by infohash. Keep source-cache format version 1, the existing `torrents` FileStats records, `filestats_verification`, manifest v5 and NFO v3 unchanged. Do not introduce a second database or a standalone state file.
4. **Record enough evidence to validate reuse.** Each terminal record stores at least the reason (`no_playable_video_files`), a fingerprint of the complete FileStats inventory used for classification, a fingerprint of the normalized video-extension policy, and a classification-policy revision. A timestamp may be retained for diagnostics; it must not affect identity or cause periodic expiry.
5. **Fingerprint the policy deterministically.** Normalize configured extensions (case, leading dot and duplicates), sort them deterministically, and include them together with an explicit classifier revision in the policy fingerprint. A change to supported extensions or to the semantics of `is_video` invalidates old decisions and causes reclassification. A change to unrelated settings must not.
6. **Skip repeated classification.** When the current hash is present in the successful complete TorrServer inventory and both the current validated FileStats fingerprint and policy fingerprint match the persisted terminal record, bypass `_collect_required_files()`, quality/NFO resolution and repeated `QUALITY_SKIP` error logging for that hash. Continue treating it as a known current inventory member, not as a missing or deferred torrent.
7. **Preserve output cleanup semantics.** The first terminal classification still removes previously managed Jellyfin/Kodi STRM/NFO output for that hash, as the current implementation intends. Commit the terminal record only after every enabled output has reconciled the skip successfully and the corresponding manifests no longer retain that hash. If cleanup or manifest reconciliation fails, do not persist a reusable terminal result; leave the item eligible for a later full reconciliation so cleanup can be retried.
8. **Do not count deterministic skips as errors.** Emit one informational/warning transition event when a terminal record is first created or invalidated/reclassified. On later matching runs, do not emit another error-level `QUALITY_SKIP`. Add a separate `quality_terminal_skipped` counter to `DONE`; exclude matching terminal skips from `quality_unresolved` and the run's `failed` count. Do not suppress real output-cleanup errors.
9. **Recover when policy or evidence changes.** If the policy fingerprint changes, or a valid current FileStats inventory no longer matches the recorded inventory fingerprint, discard the terminal decision and run normal classification. If a supported video is now present, process the torrent normally and remove its terminal record after successful cache/state persistence.
10. **Prune only on authoritative disappearance.** Remove a terminal record only after a successful complete current `action=list` inventory confirms that its infohash is absent. A list/API/network failure must preserve terminal records, matching existing source-cache pruning rules. A hash present but deferred because its FileStats cannot currently be read must not be reclassified or have old managed output removed.
11. **Keep the cache backward-compatible and failure-safe.** Older source-cache v1 files without `quality_terminal_skips` load normally. Invalid individual terminal records are ignored and re-evaluated; they must not invalidate otherwise usable FileStats cache contents. Save the new map atomically with the existing source-cache update. A cache-write failure must not make an otherwise successful media sync destructive.
12. **Keep the fast path correct.** The projection signature must continue to represent the complete current inventory and relevant configuration. A matching terminal record must not be mistaken for an unresolved/deferred source item; a policy change must force reconciliation and re-evaluate affected terminal records. Preserve managed-file integrity checks before `FAST_PATH=true`.

### Implementation tasks

- [x] Add deterministic video-extension normalization and a classifier-policy fingerprint with an explicit revision.
- [x] Add a validated, optional `quality_terminal_skips` map to source-cache v1; preserve all existing cache fields and compatibility with files that lack the map.
- [x] Calculate and persist terminal records only from complete, validated FileStats inventories.
- [x] On matching hash, inventory fingerprint and policy fingerprint, bypass repeated `_collect_required_files()` and quality/NFO preparation.
- [x] Reconcile Jellyfin and Kodi output cleanup on the first terminal classification; persist the terminal record only after all enabled outputs and manifests confirm success.
- [x] Clear/re-evaluate terminal state after a supported-video-policy or file-inventory fingerprint change; clear it when a previously skipped torrent becomes playable.
- [x] Prune terminal records only after a successful full inventory confirms source disappearance; preserve them on failed/incomplete inventory retrieval.
- [x] Add a separate `quality_terminal_skipped` summary counter. Keep deterministic terminal skips out of `quality_unresolved` and `failed`; report transition events once rather than on every full reconciliation.
- [x] Preserve the existing Jellyfin authoritative cleanup, Kodi managed-file cleanup, deferred-item preservation, and source-disappearance behavior.
- [x] Update README/CHANGELOG/ROADMAP/current-state documentation for the implemented behavior when preparing the release.
- [x] Keep source-cache v1, manifest v5 and NFO v3 unchanged unless implementation proves a serialized-format change is unavoidable and separately justified.

### Production deployment record — 2026-12-15

- Installed version: `1.4.23`; installer exit code `0`; dry-run succeeded; `torr2strm.timer` is active/enabled. The oneshot service returned `Result=success` and `ExecMainStatus=0`, then became inactive as expected.
- First timer-driven production pass: `2026-12-15 17:49:27 +05`; `torrents=5163`, `quality_ready=5151`, `quality_terminal_skipped=11`, `quality_unresolved=0`, `created=0`, `updated=0`, `unchanged=10302`, `failed=0`.
- Phase 27 evidence: `arr2torr_pending_skipped=1`; `source_requests=list:1,get:0,playlist:0,polls:0`. No TorrServer detail retrieval or polling was performed in this pass. Shared DB errors/invalid records/misses were all zero.
- Integrity evidence: `integrity_content_checks=494`, `integrity_fingerprint_hits=54370`, `integrity_fingerprint_fallbacks=0`, `integrity_fingerprint_unsupported=0`; `fast_path=false`, elapsed `92.69s`. The first run after installation established the projection state; steady-state FAST_PATH is left for the next unchanged timer run.
- After the run, the service was inactive with successful exit status and the timer showed the next activation at `17:54:40 +05`.
- Steady-state FAST_PATH acceptance: first unchanged-inventory run at `17:55:04 +05`, `fast_path=true`, elapsed `23.97s`. At `18:06:22`, a new torrent changed inventory; torr2strm used one shared FileStats row (`arr2torr_db_hits=1`) and created two outputs with no TorrServer detail/playlist/poll requests. The following run at `18:10:27` returned to `FAST_PATH=true`. Six consecutive timer-driven runs from `18:10` through `18:35` stayed on FAST_PATH (24.10–26.33s).
- Final observed pass `2026-12-15 18:35:52 +05`: `torrents=5163`, `quality_ready=5152`, `quality_terminal_skipped=11`, `quality_unresolved=0`, `created=0`, `updated=0`, `unchanged=10304`, `failed=0`; `source_requests=list:1,get:0,playlist:0,polls:0`; `integrity_content_checks=494`, `integrity_fingerprint_hits=54374`, `integrity_fingerprint_fallbacks=0`, `integrity_fingerprint_unsupported=0`, `fast_path=true`, elapsed `24.10s`. Repeated successful unchanged-inventory runs confirm steady-state behavior and safe fallback/re-entry after inventory changes.
- Release finalization: `CHANGELOG.md` and the published GitHub Release description were synchronized from the same version section. Release metadata is stable (`draft=false`, `prerelease=false`); tag `v1.4.23` still points to the original Phase 27 merge commit and both release asset digests are unchanged. The notes-sync workflow completed successfully (run #1), and repository CI passed after the documentation update (run #329).

### Regression requirements and acceptance

- A complete FileStats inventory containing only non-video files creates one terminal record on the first successful full reconciliation.
- A second full reconciliation with the same hash, identical inventory and identical policy does not rescan the files for video extensions, does not repeat the error-level event, and increments `quality_terminal_skipped` instead of `quality_unresolved`/`failed`.
- A still-listed terminal hash does not re-enter FileStats acquisition, does not consume the missing-FileStats batch, and does not trigger `action=get` or `/playlist` because of the terminal classification.
- An empty/missing/malformed/deferred FileStats inventory never creates a terminal record and preserves prior managed output.
- A different infohash with the same title is classified independently; a playable alternate release proceeds normally.
- Changing the normalized supported-extension list invalidates only the affected terminal decisions. A formerly non-playable inventory that now matches a supported extension is processed and the terminal record is cleared.
- Changing the classifier revision also forces reclassification; unrelated configuration changes do not.
- First-pass cleanup removes only files recorded as managed by the existing manifests. A failed cleanup or manifest update does not persist the terminal marker and is retried on a later full run.
- A successful full inventory that no longer contains a terminal hash prunes its record; a failed/incomplete inventory preserves it.
- Legacy source-cache v1 files without the optional map load unchanged. Malformed individual terminal records degrade to reclassification without discarding valid FileStats cache entries.
- A warmed inventory with only unchanged terminal skips can still take `FAST_PATH=true` after complete inventory/signature and managed-output integrity checks pass.
- Existing output reconciliation, source-cache pruning, deferred-item preservation, and reverse-deletion safety regressions continue to pass.

### Non-goals

- Do not infer that a torrent is terminal because TorrServer metadata is unavailable, `action=get` times out, `/playlist` fails, FileStats are absent, or quality/ffprobe metadata cannot be resolved.
- Do not mark the movie/title or Arr item as terminal; only the exact torrent infohash is classified.
- Do not delete the source torrent from TorrServer, blocklist it in Radarr/Sonarr, or alter Seerr state as part of this phase.
- Do not add automatic expiry or periodic retries for a matching terminal record. Re-evaluation is driven by changed evidence/policy or confirmed source disappearance/reappearance.


**Candidate implementation note:** the projection signature includes a deterministic digest of the terminal-skip map, so removing or corrupting an individual terminal record forces reconciliation. The marker and fingerprint state are optional top-level fields in the existing source_cache.json v1 JSON and are saved through its existing atomic-write path. The current manifest v5 and NFO format v3 are unchanged. A marker is committed only after post-reconciliation checks prove that the infohash is absent from each enabled manifest and that every former managed file is absent unless it remains legitimately referenced by another live Kodi record.

## Phase 26 — Reduce repeated FAST_PATH managed-output integrity reads (implemented in stable v1.4.22)

**Status: implemented and published in stable v1.4.22, installed on reference MINI-Ubuntu on 2026-12-14.** Local compilation and all 105 tests passed; GitHub PR #28 CI passed on 2026-12-14 using Python 3.13. The deployed FAST_PATH uses stat fingerprints for managed STRM and per-item NFO checks; the live unchanged-inventory run returned to approximately 20 seconds after initial full verification. This phase aims to reduce repeated filesystem content reads during the `FAST_PATH` integrity gate without weakening the guarantees that protect Jellyfin and Kodi managed output. The integrity gate remains mandatory; the optimization is to avoid reopening and rereading file contents when a previously verified file can be shown to be unchanged using a reliable filesystem fingerprint.

### Problem and measured baseline

- Before returning `FAST_PATH=true`, `_output_manifest_intact()` checks the current expected hash set against each manifest, validates managed paths/directories and their symlink/permission constraints, and reads managed `.strm` and per-item `.nfo` files to compare their actual contents with the expected STRM payload or NFO digest.
- The check is intentionally strong: it detects missing, replaced, modified or otherwise invalid managed output and forces normal reconciliation. It must not be removed or replaced by a check that only trusts the manifest.
- A read-only inspection of the reference-host manifests on 2026-12-14 (about 4,480 torrent records per output) counted 24,071 managed STRM records and 21,790 per-item NFO records across Jellyfin and Kodi. The current integrity routine therefore performs approximately 45,861 file-content reads on a successful fast-path check, in addition to filesystem metadata/path checks. This count excludes shared series-level `tvshow.nfo` handling.
- Observed fast-path runs around this inventory size took approximately 19–25 seconds. The repeated content reads are a significant part of the steady-state work even when managed outputs have not changed between timer runs.

### Agreed behavior

1. **Preserve the current integrity contract.** Continue checking manifest membership, expected managed paths, regular-file/type constraints, symlink safety, directory validity and permissions. Continue validating the actual STRM payload and NFO content whenever the cached filesystem evidence is absent, stale, inconsistent or insufficient.
2. **Reuse a verified filesystem fingerprint.** After a file has passed the existing full content check, retain a fingerprint for that exact managed output file. The fingerprint includes output root and filesystem type, relative path, file role, expected content digest, device, inode, file type/mode, size, `mtime_ns` and `ctime_ns`. A later fast-path check may skip reading the file contents only when a fresh filesystem metadata check confirms that the complete fingerprint is identical to the last successfully content-verified fingerprint.
3. **Bind the fingerprint to the expected output.** A cached verification is valid only for the same output root/path, file role and expected content. A changed expected STRM URL/payload or NFO digest, a changed manifest ownership record, or a moved/reassigned path must invalidate the cached verification even if the filesystem stat tuple happens to match.
4. **Fall back conservatively.** If the fingerprint record is missing, malformed, stale, incomplete, or cannot be obtained reliably—or if any stat field differs—perform the existing full content read and comparison. Refresh the fingerprint only after that full check succeeds. An unreadable file or failed full comparison must continue to fail the integrity gate and trigger the existing safe reconciliation behavior.
5. **Do not trust stat-only evidence on unsuitable filesystems.** The optimization is currently restricted to known local filesystem types (ext2/ext3/ext4, XFS, Btrfs, F2FS and ZFS) where the required metadata fields, especially `ctime_ns`, have reliable semantics. If the filesystem or runtime cannot provide that assurance, retain the current content-read verification. The fingerprint is an operational change detector, not a replacement for the manifest or a guarantee against a privileged actor capable of manipulating filesystem metadata.
6. **Keep the state backward-compatible and failure-safe.** Choose the storage location after reviewing the current manifest/cache contracts. Missing or corrupt optional fingerprint state must cause a full content check, not a failed sync or destructive cleanup. Do not silently make existing manifest v5 files unreadable; if a serialized format/version change is genuinely required, document and justify it explicitly. Persist updates atomically.
7. **Preserve FAST_PATH decision order and fallback semantics.** A successful stat-fingerprint match may avoid content reads, but it must not bypass the existing inventory projection, manifest membership comparison, directory/path checks or other integrity conditions. Any uncertainty must route to the current full verification path.
8. **Make the optimization measurable.** Add summary diagnostics sufficient to distinguish files fully content-verified, files accepted through unchanged fingerprints, and files falling back because fingerprints changed or were unusable. Compare fast-path elapsed time and read counts against the 2026-12-14 baseline without weakening the acceptance checks.
9. **Keep unrelated series/NFO work out of this phase.** Do not add memoization for repeated shared series-level `tvshow.nfo` references, and do not change `MediaInfoResolver` NFO parsing/read behavior here. The per-item NFO content checks that are already part of the general output-integrity gate remain in scope because they are part of `FAST_PATH` validation.

### Implementation tasks

- [ ] Profile and isolate elapsed time and file-read counts for the existing `_output_manifest_intact()` stages on the reference inventory.
- [x] Define a deterministic fingerprint record and its binding to output root, path, file role and expected content.
- [x] Select a backward-compatible optional persistence location; preserve existing manifest v5/source-cache v1 behavior unless a separately justified format change is necessary.
- [x] Reuse a fingerprint only after a fresh metadata check confirms every required field is unchanged.
- [x] Retain full content verification for missing, changed, malformed or unsupported fingerprints; refresh state only after successful full verification.
- [x] Preserve symlink, file-type, permission, path ownership, manifest membership and output-content checks.
- [x] Persist fingerprint updates atomically; treat unavailable/corrupt optional state as a cache miss, never as proof that an output is valid.
- [x] Add regression tests for unchanged files, content modification, same-size replacement, atomic replacement, changed expected STRM/NFO content, deleted files, symlinks, permission changes, malformed state, missing state and unsupported filesystem metadata.
- [ ] Verify on the reference host that unchanged outputs avoid most content reads while any changed or suspicious output is fully checked and reconciled safely.
- [ ] Update README/CHANGELOG/ROADMAP/current-state documentation when the implementation is released.

### Regression requirements and acceptance

- An unchanged, previously verified regular file with an identical reliable fingerprint may pass without reopening and reading its contents.
- A changed inode, device, file type/mode, size, `mtime_ns` or `ctime_ns` forces the existing full content verification.
- A file replaced atomically at the same path is detected and fully checked.
- A content change that preserves size but changes reliable change metadata is detected and fully checked.
- A changed expected STRM payload or NFO digest invalidates the old fingerprint and cannot be accepted from the stat cache.
- Missing, corrupt or incompatible fingerprint state falls back to full content verification and does not invalidate otherwise usable manifests.
- Deleted, unreadable, non-regular or symlinked managed outputs continue to fail the same integrity conditions as before.
- Manifest membership changes, torrent additions/removals and projection-signature changes continue to prevent an incorrect fast-path return.
- On filesystems with unsuitable metadata semantics, torr2strm uses the existing full content-read path.
- Existing output reconciliation, source-disappearance handling, deferred-item preservation and reverse-deletion safety regressions continue to pass.
- The measured steady-state fast-path content-read count and elapsed time decrease materially on an unchanged production inventory; correctness tests must pass independently of any performance target.

### Non-goals

- Do not remove `_output_manifest_intact()` or trust manifest records without checking the actual managed filesystem.
- Do not weaken path, symlink, file-type, permission, manifest-membership or expected-content validation.
- Do not use this phase to optimize shared series-level `tvshow.nfo` references or `MediaInfoResolver` NFO reads.
- Do not alter TorrServer inventory/FileStats acquisition, arr2torr integration, media classification, output layout, NFO format or reverse-deletion behavior.

**Candidate implementation note:** fingerprints are seeded only from files whose expected content was already read and confirmed unchanged by the output runner or by the full FAST_PATH verifier; newly created or replaced files receive a full content check before later stat-only reuse. Only per-file STRM and per-item NFO records use stat fingerprints. Shared series-level tvshow.nfo references deliberately retain their existing content-read validation; MediaInfoResolver NFO parsing is unchanged. The source-cache v1 state stores the filesystem type as well as root identity so a mount/filesystem change invalidates prior evidence.

## Phase 27 — Defer hashes owned by arr2torr pending_adds (v1.4.23)

**Status: merged as PR #29; all 112 regression tests and Python 3.14.4 compilation pass; GitHub CI (run #323) and the stable release workflow (run #23) succeeded; v1.4.23 was published and deployed on reference MINI-Ubuntu on 2026-12-15.** The official release archive checksum was verified, the pre-install backup was created, the installer and dry-run completed successfully, and the production timer was restored and confirmed active. The first timer-driven production sync completed successfully at 17:49:27 +05; its measured result is recorded below. This phase removes duplicate TorrServer metadata activation while arr2torr is already responsible for obtaining and validating a torrent's FileStats. It changes torr2strm only; arr2torr's code, database schema, timers, quotas and retry policy remain unchanged.

### Problem and ownership contract

- arr2torr creates a row in pending_adds before submitting action=add. That row remains while the hash is being verified, enters retry-wait between attempts, and remains in failed after terminal failure until explicitly requeued or reactivated by a new Grab.
- torr2strm previously consulted only torrent_file_stats. A miss did not distinguish an arr2torr-owned hash from a manual/unknown torrent, so it could start its own action=get, playlist metadata activation and poll loop while arr2torr was already querying the same hash. This duplicates load on TorrServer and caused per-hash FileStats retry/deferred warnings during the arr2torr verification window.
- A successful arr2torr confirmation writes torrent_file_stats and deletes the corresponding pending_adds row in one SQLite transaction. That atomic transition is the ownership handoff: before it, arr2torr owns the hash; after it, torr2strm can consume the validated shared FileStats row.
- A row with status failed is still present and must continue to be treated as arr2torr-owned. It must not be interpreted by torr2strm as permanently unusable, and torr2strm must not create a separate no-retry terminal marker for it. Rechecking/requeueing such a hash remains arr2torr's responsibility.

### Agreed behavior

1. **Keep the existing source priority.** Use valid FileStats in current TorrServer action=list data first, then the local torr2strm source cache. Only if both miss, query arr2torr's shared DB. This avoids SQLite work for torrents that already have a complete usable inventory and avoids TorrServer detail work for local/shared cache hits.
2. **Use an indexed point lookup, not a table scan.** Query SELECT 1 FROM pending_adds WHERE hash = ? LIMIT 1; the supported arr2torr schema defines hash as its primary key. Do not read all pending hashes into memory and do not enumerate old failed records. Do not add a status filter: any row, including pending, retry_wait, verification_retry_wait or failed, is sufficient to defer TorrServer-side FileStats acquisition.
3. **Observe one consistent SQLite state.** Perform the pending lookup and, when there is no pending row, the torrent_file_stats row lookup within one read transaction. This preserves the atomic arr2torr transition: a reader sees either the pending row or the committed FileStats row, not an intermediate state. Retain URI mode=ro, PRAGMA query_only=ON, bounded SQLite waits, and the existing schema/checksum/FileStats validation.
4. **Defer an arr2torr-owned hash for the current run.** Do not call TorrServer action=get, playlist, action=drop, metadata activation or polling for a hash identified in pending_adds. Do not add it to torr2strm's own FileStats retry-attempt map and do not count it as a torr2strm FileStats failure. Clear any older torr2strm-local FileStats terminal marker for that hash so a later disappearance from pending_adds re-enables normal fallback. Emit a distinct arr2torr_pending_skipped diagnostic and a bounded summary event. Do not log full row content or unrelated arr2torr metadata.
5. **Status does not change ownership.** A failed row is deferred exactly like an active/retry-wait row. Re-enabling it via arr2torr --retry-failed or a newer Grab does not require torr2strm cache invalidation; the row remains present. Once arr2torr succeeds and removes the row while committing FileStats, the next run consumes torrent_file_stats, warms its own source cache, and continues normal synchronization.
6. **Preserve existing outputs.** Add arr2torr-pending hashes to the run's retained/deferred set so both output runners retain any previous manifest record and managed files. A pending hash is still present in the authoritative TorrServer inventory; it must never be treated as missing or trigger reverse deletion, stale-path cleanup, terminal no-video classification, or a terminal quality_unresolved decision merely because FileStats are not yet available.
7. **Keep pending state ephemeral.** Do not create a second DB, extra state file, source-cache pending marker, terminal marker, expiry timer or per-hash retry state in torr2strm. The state is read from arr2torr on each run. After an ownership change, the next run naturally observes it.
8. **Keep FAST_PATH available.** Include the sorted current pending-hash set in the projection signature. When the complete TorrServer inventory is covered by ordinary snapshots plus arr2torr-pending hashes (and there are no other deferred or failed items), allow projection/integrity validation to continue. For each enabled output, include only pending hashes already present in that output's old manifest in the expected manifest membership set; keep verifying those managed records and their files with the existing integrity/fingerprint rules. Persist the signature with the pending-hash set only after the normal output/manifest checks succeed. A stable pending-only inventory must be eligible for FAST_PATH on the next run, rather than forcing full reconciliation every five minutes.
9. **Preserve fallback for manual additions.** If the hash is absent from pending_adds, keep the existing TorrServer acquisition and three-attempt verification behavior. If arr2torr DB is missing/unavailable, pending table/schema is unavailable, or the hash is not indexed as required, retain the established fail-open TorrServer fallback and emit a diagnostic; do not scan the table to compensate. Continue to treat invalid/missing torrent_file_stats rows as ordinary cache misses when there is no pending row.
10. **Do not mutate arr2torr.** The new reader is strictly read-only. No schema migration, write, delete, checkpoint, lock administration, table cleanup, timer or arr2torr service change is allowed.
11. **Keep serialized contracts unchanged.** Source-cache remains v1, manifest remains v5, NFO format remains v3. Do not write pending hashes or ownership state to source_cache.json; only the existing projection signature changes because it includes current external ownership state.

### Implementation tasks

- [x] Extend the existing read-only arr2torr reader to recognize a primary-key pending_adds.hash and issue a single-hash lookup.
- [x] Read pending ownership and validated torrent_file_stats from the same SQLite read transaction.
- [x] Check pending ownership after current action=list and local source-cache FileStats miss; pending state takes precedence over querying torrent_file_stats.
- [x] Defer hashes in all pending states, including failed, without TorrServer detail/playlist/poll requests or torr2strm verification-attempt consumption; clear any older local failure marker.
- [x] Preserve pending hashes in each output manifest and include them in the projection signature/FAST_PATH membership checks.
- [x] Add separate arr2torr_pending_skipped summary accounting; exclude pending-only deferrals from quality_unresolved/failed.
- [x] Preserve the existing fallback for absent hashes and an unavailable/incompatible pending lookup; never enumerate the entire pending table.
- [x] Add regressions for all four pending statuses, atomic transition to shared FileStats, read-only access, no TorrServer detail work, preserved manifests, pending-only FAST_PATH and no-pending fallback.
- [x] Review merged PR #29 and CI; GitHub CI run #323 and stable release workflow run #23 succeeded. Publish stable v1.4.23 through the normal RELEASE_VERSION trigger.
- [x] Install the official archive on reference MINI-Ubuntu after verifying SHA256SUMS; create a pre-install backup; preserve production config, manifests, output trees, TorrServer inventory, arr2torr database and source cache.
- [x] Complete the controlled dry-run and first production sync; confirm pending-hash deferral, zero TorrServer detail/playlist/poll requests in the pass, unchanged outputs, and successful timer operation.
- [x] Finalize `CHANGELOG.md` and synchronize the published stable GitHub Release description from that version section using the dedicated notes-sync workflow; retain the existing tag target and release assets unchanged.
- [x] Confirm steady-state FAST_PATH on unchanged inventory and correct invalidation/recovery after an inventory change. First unchanged run entered `FAST_PATH=true` at 17:55:04 in 23.97s; after a new torrent was detected and two outputs were created at 18:06:22, the next run returned to `FAST_PATH=true` at 18:10:27. Six consecutive timer-driven runs from 18:10 through 18:35 remained on FAST_PATH.

### Regression requirements and acceptance

- A hash present in pending_adds with status pending, retry_wait, verification_retry_wait or failed is skipped by torr2strm when its current list/local FileStats are unavailable.
- For a pending hash, action=get, playlist, metadata activation and polling are all zero; its own verification attempt count is not created or incremented.
- The lookup is a primary-key point query by hash. No whole-table read, sorting or loading of all pending rows occurs.
- A read-only connection cannot modify either pending_adds or torrent_file_stats; a malformed/unavailable optional integration falls back according to the existing safe behavior.
- When arr2torr atomically writes validated FileStats and deletes the pending row, the next run reads that FileStats row without TorrServer detail activation and warms the local source cache.
- A still-listed pending hash retains prior output manifest records/files and is never reverse-deleted or cleaned up as a disappeared source torrent.
- A stable inventory whose only deferred members are pending hashes can enter FAST_PATH after the pending set is represented in the saved projection signature and all retained output records pass existing integrity checks.
- If a pending hash disappears from the table without a FileStats row, the next run resumes the existing TorrServer fallback, including for previously failed hashes.
- Manual TorrServer additions absent from pending_adds retain current FileStats acquisition behavior.
- The arr2torr database bytes/schema, arr2torr code/config/timers, source-cache v1 serialized fields, manifest v5 and NFO v3 remain unchanged.

### Non-goals

- Do not change arr2torr retry counts, backoff, slot quotas, --retry-failed, release selection, terminal failure or cleanup behavior.
- Do not remove any TorrServer item or modify TorrServer runtime/database state as part of this phase.
- Do not disable FileStats processing from valid current action=list data or local source-cache hits; the pending lookup exists to suppress duplicate fallback retrieval when those sources are missing.
- Do not block or permanently exclude manual TorrServer additions that have no pending_adds row.
- Do not add a local failed terminal marker, periodic expiry, retry loop or independent pending queue in torr2strm.
