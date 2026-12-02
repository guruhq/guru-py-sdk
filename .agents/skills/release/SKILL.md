---
name: release
description: Release a new version of guru-sdk to PyPI. Use when asked to release, publish, cut a release, bump the version, ship a new version to PyPI, or tag a release.
---

# Skill: Release

## When to Use
When someone asks to release, publish or tag a new version of `guru-sdk`.

## How Publishing Works
- Pushing a tag `vX.Y.Z` starts the CircleCI `release` workflow: `check`, then `publish`.
- `publish` fails unless the tag equals `v` + `src/guru_sdk/_version.py`. It then builds, runs `twine check --strict`, and uploads with `--skip-existing`.
- The upload uses the CircleCI env var `PYPI_TOKEN`, a PyPI token scoped to `guru-sdk` only. The project is owned by Guru's paid PyPI organization. Nobody uploads by hand any more.
- PyPI never accepts a version twice. A published version can't be replaced, only yanked, so get the version right before tagging.

## Instructions

### 1. Pick the version
1. Read `src/guru_sdk/_version.py` and the `[Unreleased]` section of `CHANGELOG.md`.
2. Check what is already on PyPI: `curl -s https://pypi.org/pypi/guru-sdk/json | python3 -c "import json,sys;print(sorted(json.load(sys.stdin)['releases']))"`.
3. Propose a version using SemVer. While the major version is 0, breaking changes bump the minor version (0.1.0 → 0.2.0) and fixes bump the patch version (0.1.0 → 0.1.1).
4. Confirm the version with the user before changing anything.

### 2. Prepare the release PR
1. Branch from an up-to-date `main`, e.g. `release/vX.Y.Z`.
2. Set `__version__` in `src/guru_sdk/_version.py`.
3. In `CHANGELOG.md`, move the `[Unreleased]` entries under `## [X.Y.Z] - YYYY-MM-DD` and leave an empty `## [Unreleased]` above it.
4. Run `uv run make check`.
5. Build and check the package locally:
   ```bash
   rm -rf dist && uv build && uv run python -m twine check --strict dist/*
   tar tzf dist/*.tar.gz | awk -F/ '{print $2}' | sort -u
   ```
   The sdist should hold only `src/`, `tests/`, README, CHANGELOG, LICENSE, pyproject and PKG-INFO. If it shows more, fix the `[tool.hatch.build.targets.sdist]` include list.
6. Commit, push and open a PR titled `release: vX.Y.Z`.

### 3. Tag after merge
1. Wait until the PR is merged. Don't tag an unmerged branch.
2. `git checkout main && git pull`, then confirm `_version.py` on `main` says `X.Y.Z`.
3. **Ask the user before pushing the tag.** It publishes to PyPI and can't be undone.
4. `git tag vX.Y.Z && git push origin vX.Y.Z`

### 4. Verify
1. Watch the CircleCI statuses on the tagged commit until `check` and `publish` both finish:
   `gh api repos/guruhq/guru-py-sdk/commits/$(git rev-list -n1 vX.Y.Z)/statuses --jq '.[] | "\(.context) \(.state) \(.target_url)"'`
2. Confirm PyPI lists the version (the JSON API from step 1.2).
3. Install it into a scratch environment and import it:
   `uv venv <scratch>/.venv && uv pip install --python <scratch>/.venv guru-sdk==X.Y.Z && <scratch>/.venv/bin/python -c "import guru_sdk; print(guru_sdk.__version__)"`
4. Report the PyPI URL and the CircleCI run links to the user.

## If Publish Fails
- **"Tag vX.Y.Z does not match package version"**: the tag was pushed without the version bump. Delete the tag (`git push origin :refs/tags/vX.Y.Z && git tag -d vX.Y.Z`), land the bump, and tag again.
- **403 / invalid credentials**: `PYPI_TOKEN` in CircleCI is missing, expired or revoked. A PyPI org Owner creates a new token (Account settings > API tokens, scope `guru-sdk`; your account needs a role on the project for it to appear in the dropdown) and replaces the CircleCI env var. Then rerun the `publish` job from CircleCI. Don't re-tag.
- **twine check fails**: the metadata or README won't render on PyPI. Fix it in a PR, bump the patch version, and tag again.

## Don't
- Don't upload by hand with `uv publish` or `twine upload`. Releases go through the tag.
- Don't create or store an all-projects PyPI token.
- Don't put a token in a file, a command line or the chat.
