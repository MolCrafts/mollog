---
name: mollog-docs
description: Updates mollog's Zensical documentation site and docstrings to match a behavior or public API change. Use when a change touches the public API in src/mollog/__init__.py, user-visible logging behavior, or a page under docs/.
---

# mollog-docs

Documentation rules are in AGENTS.md `## Documentation` (Zensical site in
`docs/`, Google-style docstrings); `CONTRIBUTING.md` "Change Expectations"
asks for `README.md` and `docs/` updates when behavior or public interfaces
change.

## Steps

1. **Find the affected page.** Tutorials are `docs/getting-started.md`,
   `configuration.md`, `context.md`, `behavior.md`, `rich.md` and
   `logfire.md`; `docs/api.md` is the hand-written API reference.
2. **Update prose, examples and `docs/api.md` together.** Every signature
   or default you change in `src/mollog/` must read the same in the docs,
   in `README.md`, and in the Google-style docstring.
3. **Register new pages.** Add any new page to `nav` in `zensical.toml`.
4. **Note user-facing highlights if wanted.** `docs/release-notes.md` holds
   optional highlights; there is no `CHANGELOG.md` (see `RELEASING.md`).
5. **Build strictly.** `uv run --extra docs zensical build --strict`; use
   `zensical serve` to preview.

## Done when

- Docs, `README.md` and docstrings describe the current behavior.
- The strict docs build passes with no warnings.
