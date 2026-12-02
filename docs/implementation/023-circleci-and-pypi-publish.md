# Iteration 023 - CircleCI Pipeline + PyPI Publish

**Date**: 2026-12-02
**Status**: Complete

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

## How 0.1.0 Was Released

1. `0.1.0` was uploaded by hand with a temporary all-projects token, since a project-scoped token can't exist before the project does.
2. The token belonged to an account in Guru's **Community** PyPI org, so the project landed there. It was moved with **guru-sdk > Manage > Settings > Transfer project** to Guru's paid org. The name, URL and release are unchanged by a transfer.
3. The `guru-sdk` project did not show in the token scope dropdown until the account had a role on the project in the paid org.
4. A `guru-sdk`-scoped token named `circleci-guru-sdk` was added to CircleCI as `PYPI_TOKEN`, and the all-projects token was deleted.
5. Tag `v0.1.0` was pushed. The `release` workflow's `check` and `publish` jobs passed on `908987e`.

Later releases follow `.agents/skills/release/SKILL.md`.
