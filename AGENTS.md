# AGENTS.md — mollog

The single instruction file for every coding agent in this repository (Claude
Code reads it natively; Codex and others read it by name). The repository
carries no `.claude/` tree: stable decisions live here, and step-by-step
procedures live as standard Agent Skills in `.agents/skills/`.

## What this is

`mollog` is a structured logging library for the molcrafts ecosystem
(Python 3.12+, runtime dependency-free except for `rich`; stage: stable). It
ships trace/debug/info/warning/error/critical levels, structured `extra=`
fields, JSON / stdlib-style / rich formatters, a bridge that funnels stdlib
`logging` into mollog, and an optional Pydantic Logfire integration.
Distributed on PyPI as `molcrafts-mollog`. The architecture is layered.

| Path | What |
|---|---|
| `src/mollog/` | the package source |
| `tests/` | the pytest suite |
| `docs/` | the public documentation (Zensical site) |

## Design preferences

### What must never change casually

- **The top-level public API** in `src/mollog/__init__.py`: the
  stdlib-flavored helpers (`trace`, `debug`, `info`, `warning`, `error`,
  `critical`, `exception`), `get_logger`, `configure`, `set_level`, the level
  constants, and `LogRecord`. Per `CONTRIBUTING.md`, public APIs follow
  semver: breakages are deliberate and scheduled for major releases only.
- **The `StdlibBridgeHandler` contract** in `_stdlib_bridge.py`: third-party
  libraries route through this handler, so behavior changes propagate widely.
- **The Pydantic Logfire integration shape** in `_logfire.py`: it depends on
  Logfire's public API; pin and verify on dependency bumps.
- **No runtime dependencies beyond `rich`.** The runtime package stays
  dependency-free apart from `rich` (per the `CONTRIBUTING.md` change
  expectations).

## Testing

Tests live in `tests/` and run with pytest.

## Build and gates

The checks are in `.github/ci.toml`; `molci check` runs them by hand, and a
push runs every check that it can break (`CONTRIBUTING.md`, "CI").

```bash
uv sync --extra dev                                         # install
ruff check . && ruff format --check . && ty check src/      # check
pytest tests/ -q                                            # test
pytest {path} -v                                            # one test file
pytest --cov=src/mollog tests/                              # coverage
```

## Documentation

The public documentation is the Zensical site under `docs/`. Docstrings are
Google style.

## Workflow

For non-trivial work: plan first, then implement, then review.
