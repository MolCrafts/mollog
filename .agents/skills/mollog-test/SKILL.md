---
name: mollog-test
description: Writes or changes mollog pytest tests and runs them the way the repository does. Use when adding a feature or bug fix to src/mollog/ or when a test in tests/ needs to change.
---

# mollog-test

mollog tests are plain pytest under `tests/` (AGENTS.md `## Testing`). The
APIs and contracts a test must protect are listed in AGENTS.md
`## Design preferences`.

## Steps

1. **Install the dev extra.** Run `uv sync --extra dev`; it includes `logfire` for
   `tests/test_logfire.py`.
2. **Find the mirror file.** `src/mollog/_<module>.py` is tested in
   `tests/test_<module>.py`; the top-level helpers are covered by
   `tests/test_module_api.py`, cross-module behavior by
   `tests/test_integration.py`.
3. **Write the failing test first.** For a bug fix, reproduce it in a test
   and watch it fail before changing source.
4. **Pin the protected contracts.** Changes to the public API in
   `src/mollog/__init__.py`, `StdlibBridgeHandler` or the Logfire
   integration need a test that asserts the contract AGENTS.md
   `## Design preferences` names.
5. **Run the single file, then the suite.** `pytest tests/test_<module>.py -v`,
   then `pytest tests/ -q`.

## Done when

- The new test fails without the change and passes with it.
- `pytest tests/ -q` passes with no new skips or xfails.
