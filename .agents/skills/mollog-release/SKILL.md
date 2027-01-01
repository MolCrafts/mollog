---
name: mollog-release
description: Releases mollog to PyPI by bumping the static version, tagging vX.Y.Z and following the release workflow to a published GitHub release. Use when the user asks to cut, tag or publish a mollog release.
---

# mollog-release

The procedure is owned by `RELEASING.md`; `.github/workflows/release.yml`
checks that the tag is the version and that `master` passed on it, builds and
publishes through PyPI trusted publishing.

## Steps

1. **Set the version.** Edit `version` under `[project]` in
   `pyproject.toml`; it must equal the tag without the `v`.
2. **Refresh highlights if kept.** Optionally add a section for the version
   to `docs/release-notes.md` (newest first, as the existing entries are).
3. **Run the gates.** `molci check` must pass.
4. **Build and check the artifacts.** `uv build` then
   `uvx twine check --strict dist/*`.
5. **Dry-run if unsure.** `gh workflow run release.yml` runs everything but
   the upload (`workflow_dispatch`).
6. **Tag and push only on the user's instruction.**

   ```bash
   git tag vX.Y.Z
   git push origin vX.Y.Z
   ```

7. **Watch the workflow.** `build` and `pypi` must succeed; fix and re-tag only with the user's
   consent.
8. **Publish the GitHub release.** Draft notes from
   `git log <previous-tag>..vX.Y.Z` or from `docs/release-notes.md`.

## Done when

- `molcrafts-mollog` X.Y.Z is on PyPI.
- A GitHub release exists for `vX.Y.Z`.
