# Stable release publication

Stable releases are published by GitHub Actions. Do not create the tag or GitHub Release manually. The workflow is intentionally driven by a change to `RELEASE_VERSION` on `main`.

## Prepare the release

1. Create a short-lived release-preparation branch from the current `main`.
2. Complete implementation and regression tests. Update the top entry in `CHANGELOG.md` under an exact heading such as `## 1.4.20`.
3. Set all three software-version sources to the same value:
   - `VERSION`
   - `RELEASE_VERSION`
   - the `VERSION = "..."` constant in `torr2strm.py`
4. Update version-sensitive documentation: README release status, `project/CURRENT_STATE.md`, `project/VERSIONS.md`, and the relevant roadmap phase/status. Keep manifest schema, NFO format, and source-cache version separate; do not increment them unless their serialized formats actually change.
5. Check the release package file set in `.github/workflows/release.yml`. It includes `torr2strm.py`, `CHANGELOG.md`, `README.md`, `install.sh`, `VERSION`, and the `etc`, `systemd`, `tests`, `docs`, and `project` directories. Add or remove package paths there deliberately when packaging changes.
6. Open a pull request to `main`. The pull-request CI compiles the Python files and runs the full pytest suite. Review the diff, especially the version markers, changelog, configuration example, installation guide, and roadmap.
7. Merge the reviewed PR using the repository's normal merge policy. The merge commit must contain the updated `RELEASE_VERSION`.

## Automatic publication

A push to `main` that changes `RELEASE_VERSION` triggers `.github/workflows/release.yml`. The workflow:

1. Confirms `VERSION`, `RELEASE_VERSION`, and the code's `VERSION` constant match and follow the supported version syntax.
2. Compiles `torr2strm.py` and `tests`, then runs the complete pytest suite.
3. Builds `torr2strm-vX.Y.Z.tar.gz` from the reviewed package file set.
4. Generates `SHA256SUMS` and verifies the archive checksum.
5. Extracts release notes from the matching `CHANGELOG.md` version section.
6. Creates the `vX.Y.Z` tag and stable GitHub Release against the triggering main commit, uploading the archive and `SHA256SUMS`.

The workflow retries transient GitHub release API failures. If a release already exists, it checks that the tag is an ancestor of the workflow commit and that the packaged source files are byte-for-byte identical before it repairs/uploads assets. It must refuse to overwrite a tag with different package content.

## Verify the published release

After the workflow completes, verify all of the following:

- PR CI and main-branch CI succeeded.
- The release workflow succeeded.
- `vX.Y.Z` exists and points to the main commit that triggered publication.
- The GitHub Release is stable (not draft or prerelease).
- Both `torr2strm-vX.Y.Z.tar.gz` and `SHA256SUMS` are attached.
- The archive checksum matches `SHA256SUMS`.
- The archive's `VERSION` and `--version` output match the tag.
- The release page notes correspond to the current Changelog section.

Do not deploy merely because the tag exists. Verify the archive and tests first, then follow [installation and upgrade](installation.md). Preserve production config, manifests, output trees, TorrServer inventory and the source cache. The installer intentionally does not start the service or timer; validate with a controlled dry run, perform the separately approved production sync, and enable the timer only after acceptance.

## Current baseline

The previous stable release is [v1.4.19](https://github.com/evgendman/torr2strm/releases/tag/v1.4.19), published on 2026-12-11. The v1.4.20 implementation and live production acceptance are recorded in [PR #27](https://github.com/evgendman/torr2strm/pull/27), `CHANGELOG.md`, `ROADMAP.md`, and `project/CURRENT_STATE.md`. Once PR #27 is merged, its `RELEASE_VERSION` change triggers the normal workflow and publishes the v1.4.20 tag, archive and checksum automatically. Do not create the tag or release manually.
