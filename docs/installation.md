# Installation and upgrade

The standalone package installs the application, example configuration and systemd units:

- `/opt/torr2strm/torr2strm.py`
- `/etc/torr2strm/config.toml.example`
- `/etc/torr2strm/config.toml` (created only when it does not already exist)
- `/etc/systemd/system/torr2strm.service`
- `/etc/systemd/system/torr2strm.timer`

Requirements: Python 3.11 or newer, systemd, and a reachable TorrServer HTTP API. The service does not run local ffprobe, request TorrServer `/ffp/`, or call external metadata providers.

## Install a stable release

Use an official tag and its two release assets. The release page is the source of truth for the current stable version: [GitHub Releases](https://github.com/evgendman/torr2strm/releases).

The following example uses v1.4.19; change `VERSION` only to another published stable version.

\`\`\`bash
set -euo pipefail

VERSION=1.4.19
WORKDIR="$HOME/torr2strm-release-v$VERSION"
RELEASE_URL="https://github.com/evgendman/torr2strm/releases/download/v$VERSION"

mkdir -p "$WORKDIR"
cd "$WORKDIR"

curl -fL "$RELEASE_URL/SHA256SUMS" -o SHA256SUMS
curl -fL "$RELEASE_URL/torr2strm-v$VERSION.tar.gz" -o "torr2strm-v$VERSION.tar.gz"
sha256sum -c SHA256SUMS

tar -xzf "torr2strm-v$VERSION.tar.gz"
cd "torr2strm-v$VERSION"

python3 -m compileall -q torr2strm.py tests
python3 torr2strm.py --version
\`\`\`

The GitHub release workflow has already run the complete pytest suite before publishing the archive. To repeat the suite locally, create a virtual environment and install pytest there rather than modifying the system Python:

\`\`\`bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip pytest
python -m pytest -q
\`\`\`

Before installation, back up the executable, configuration and unit files. Keep the backup under the user's home directory or another deliberate backup location, not in a disposable temporary directory.

\`\`\`bash
set -euo pipefail

BACKUP="$HOME/torr2strm-backup-v$VERSION-$(date +%Y%m%dT%H%M%S)"
mkdir -m 0700 "$BACKUP"

sudo cp -a /opt/torr2strm/torr2strm.py "$BACKUP/"
sudo cp -a /etc/torr2strm "$BACKUP/config"
sudo cp -a /etc/systemd/system/torr2strm.service /etc/systemd/system/torr2strm.timer "$BACKUP/"

systemctl is-enabled torr2strm.timer > "$BACKUP/timer-enabled" 2>&1 || true
systemctl is-active torr2strm.timer > "$BACKUP/timer-active" 2>&1 || true

printf 'Backup: %s\\n' "$BACKUP"
\`\`\`

Run the installer from the extracted release directory:

\`\`\`bash
sudo ./install.sh
/usr/bin/python3 /opt/torr2strm/torr2strm.py --version
\`\`\`

The installer stops the timer and service, replaces the program and shipped units, preserves an existing `/etc/torr2strm/config.toml`, and runs `systemctl daemon-reload`. It remembers whether the timer was enabled and restores its enabled/disabled state, but it does not start the timer or the service. It does not clear either output root, either manifest, TorrServer data, or the source cache.

Review the production configuration and run a controlled dry run before enabling scheduled execution:

\`\`\`bash
sudo /usr/bin/python3 /opt/torr2strm/torr2strm.py \\
  --config /etc/torr2strm/config.toml --dry-run

systemctl show torr2strm.service -p Result -p ExecMainStatus --no-pager
sudo journalctl -u torr2strm.service -n 100 --no-pager
\`\`\`

`--dry-run` does not create, update or delete managed STRM/NFO output files, manifests or directories, and it does not remove source torrents. It does read TorrServer and may update the source-cache metadata to remove the obsolete v1.4.18 `filestats_cursor` field. If notifications are enabled, dry-run events may still be dispatched through Apprise; use a separate temporary configuration with notifications disabled when notification side effects are not wanted.

After reviewing the result, start the timer only when scheduled synchronization is approved:

\`\`\`bash
sudo systemctl enable --now torr2strm.timer
systemctl list-timers --all torr2strm.timer --no-pager
systemctl is-active torr2strm.timer
\`\`\`

Enabling the timer can trigger a catch-up run when its monotonic schedule is already due. Follow the service journal until a `DONE` line and verify `Result=success` and `ExecMainStatus=0`.

## Upgrade and rollback safety

For an in-place upgrade, preserve the production TOML file, TorrServer inventory, both configured output roots and both manifests. Manifest schema v5, NFO format v3 and source-cache v1 are compatible with v1.4.19; no clean rebuild or cache reset is required.

To roll back, stop the timer, wait for the oneshot service to finish, restore the backed-up executable, configuration and unit files, run `sudo systemctl daemon-reload`, and restore the timer state recorded before installation. Start the timer only if it was active before the upgrade and the rollback has been reviewed. Do not delete or replace generated output roots, manifests, TorrServer data or source-cache contents as part of a code rollback.
