# Iteration 023 - CircleCI Pipeline + PyPI Publish

**Date**: 2026-12-02
**Status**: In progress (repo side done; first upload and tag pending)

## Goal

Get `guru-sdk` onto PyPI under the Guru PyPI organization, with CircleCI running quality gates on every branch and publishing on version tags.

## What Was Done

- **CircleCI project set up** for `guruhq/guru-py-sdk`. The first `check` run on `main` (`be8e59c`) passed.
- **`.circleci/config.yml`**
  - The `ci` workflow no longer runs on tags, so a release runs `check` once (in `release`), not twice.
  - pytest writes `test-results/junit.xml`, so `store_test_results` has something to store.
  - The publish job fails unless the tag equals `v` + `_version.py`, runs `twine check --strict`, and uploads with `--skip-existing`. The tag check keeps `--skip-existing` from turning a forgotten version bump into a green build that publishes nothing.
- **twine bumped to `>=7.0`** (locked 7.0.0). Current hatchling writes `Metadata-Version: 2.5`, which twine 6.2.0 rejects as invalid. The previous publish job would have failed on its first run.
- **sdist trimmed** with `[tool.hatch.build.targets.sdist] include`. It went from 316K (every tracked file: `docs/`, `swagger/`, `.agents/`, `CLAUDE.md`, `.vscode/`, ...) to 144K (`src/`, `tests/`, README, CHANGELOG, LICENSE, pyproject). Tests pass from the extracted sdist.
- **README** install section now leads with `pip install guru-sdk` / `uv add guru-sdk`. The Migration Guide link is absolute, since relative links break on the PyPI project page.
- **CHANGELOG** has a `0.1.0` section.

## Publishing Approach: Project-Scoped Token

PyPI Trusted Publishing (OIDC, no stored secret) was the first choice, but PyPI's trusted publisher providers are GitHub Actions, GitLab CI/CD, Google Cloud and ActiveState. CircleCI's docs describe a PyPI OIDC flow, but PyPI does not offer CircleCI in its publisher form. The pipeline therefore uses a `PYPI_TOKEN` environment variable scoped to the `guru-sdk` project.

## Remaining Steps (manual)

1. Upload `0.1.0` by hand from a clean `main` with a temporary account-wide token: `rm -rf dist && uv build && uv publish`.
2. Add the `guru-sdk` project to the Guru PyPI organization.
3. Create a token scoped to `guru-sdk`, add it in CircleCI as `PYPI_TOKEN` (Project Settings > Environment Variables), and delete the account-wide token.
4. `git tag v0.1.0 && git push origin v0.1.0`. The publish job skips the existing files and passes.

Later releases: bump `src/guru_sdk/_version.py`, move CHANGELOG `[Unreleased]` entries under the new version, merge, tag `vX.Y.Z`, push the tag.
