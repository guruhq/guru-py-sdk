# Iteration 023 - CircleCI Pipeline + PyPI Publish - Learnings

## What Went Wrong

1. **A vendor's docs can claim an integration the other side does not offer.** CircleCI documents trusted publishing to PyPI, but PyPI's publisher form has no CircleCI provider. The plan was built on CircleCI's page and had to fall back to a token once the PyPI form was opened.
2. **A publish job that has never run is untested.** The publish job pinned twine 6.2.0 through the lockfile, and current hatchling emits `Metadata-Version: 2.5`, which that twine rejects. It would have failed on the first tag. Running `twine check` on a local build found it.
3. **Check which PyPI account a token belongs to before the first upload.** The first upload creates the project under that account's org. Ours landed in the Community org and had to be transferred to the paid one.
4. **PyPI keeps org roles, project roles and token scopes separate.** A project only appears in the token scope dropdown when your account has a role on it.
5. **Hatch's default sdist ships every git-tracked file**, including internal docs and agent instructions.

## Rules Going Forward

- **For any integration between two services, confirm support on both sides** (here: the PyPI publisher form, not only CircleCI's docs) before planning around it.
- **Before tagging a release, run `uv build` and `uv run python -m twine check --strict dist/*` locally.** CI now runs the same check before upload.
- **Inspect the sdist (`tar tzf dist/*.tar.gz`) when packaging config changes**, and keep the sdist include list in `pyproject.toml` current if new top-level files are needed to build or test.
- **PyPI never accepts a version twice.** Bump `_version.py` before every tag. The publish job fails if the tag and `_version.py` disagree.
- **`--skip-existing` hides mistakes unless something else guards the version.** Pair it with a check that the tag matches the package version.
- **Releases go through the `release` skill** (`.agents/skills/release/SKILL.md`), not hand uploads.
