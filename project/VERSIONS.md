# Version model
Software version: 1.4.19 (candidate; local 75-test suite passed on MINI-Ubuntu; CI/release/deployment pending).
Software version: 1.4.19 (candidate; deployment pending).

v1.4.19 removes the persisted FileStats queue cursor and selects the first eligible hashes in the order returned by TorrServer action=list. Successful FileStats acquisitions naturally advance the queue; per-torrent failures are retried next run and become terminal after the third completed failed check. The explicit batch setting is 75; zero disables the cap. Existing source-cache v1 data, per-hash verification state, manifest schema v5 and NFO format v3 are retained.

Manifest schema: v5.

NFO format: v3.

These version domains are intentionally independent. In v1.4.11, NFO serialization no longer embeds the application release version in its generated-by header, preventing app-only upgrades from rewriting sidecars. NFO content and `NFO_FORMAT_VERSION` remain significant and must trigger updates when they actually change. Manifest v5 and NFO format v3 are unchanged; no data migration is required. Canonical Kodi series names/years and transient quality-failure retention are synchronization behavior changes, not manifest schema changes. Keep any future schema version change explicit and independent of the software version.

Reference deployment follow-up (2026-10-27): the installed v1.4.14 source matches the verified official release source; the first live sync completed successfully with no output changes. The calendar-timer experiment was reverted because the `NEXT=-` observation occurred while the Type=oneshot service was still running and did not establish a timer defect. The reference host now uses `OnBootSec=2min` plus `OnUnitActiveSec=5min`, retaining the 15-second randomized delay and one-second accuracy. `systemd-analyze verify` passed; after the run completed at 22:42:57 +05 with exit status 0, the timer was active/enabled and scheduled its next trigger for 22:45:20 +05. This does not change application version 1.4.14, manifest schema v5, or NFO format v3.