# mollog

[![CI](https://img.shields.io/github/actions/workflow/status/MolCrafts/mollog/test.yml?label=CI)](https://github.com/MolCrafts/mollog/actions/workflows/test.yml)
[![PyPI](https://img.shields.io/pypi/v/molcrafts-mollog?label=PyPI)](https://pypi.org/project/molcrafts-mollog/)
[![License](https://img.shields.io/badge/license-BSD--3--Clause-blue)](LICENSE)

mollog is a structured logging library for Python. A log call takes a message
and keyword fields; the fields stay on the record as data and are written as
plain text, JSON, Rich console output or a standard-library `%`-style format
string. mollog follows the interface of the standard-library `logging` module:
`basicConfig`, `getLogger`, the level constants and the camelCase logger
methods are present under their `logging` names, and a bridge routes the
records that other libraries emit through `logging` into the same logger
hierarchy. It is written in Python, is used as an imported library, and has
one runtime dependency, Rich; a Pydantic Logfire back end is optional.

The standard `logging` module carries structured data only through an `extra`
dictionary and formatter configuration, and a program that adopts a separate
structured logger ends up with two logging systems, its own and the one its
dependencies still write to, each configured on its own. mollog is built as a
superset of `logging` that a project adopts by changing the import: existing
format strings and logger names keep working, structured fields, bound context
and context-local scopes are added on top, and one configuration governs every
record in the process, whichever library emitted it.

## Installing mollog

mollog is published on PyPI as `molcrafts-mollog` and imported as `mollog`. It
requires Python 3.12 or later and Rich 13 or later.

```bash
pip install molcrafts-mollog
```

The Logfire back end needs the `logfire` package, version 3 or later, which the
`logfire` extra installs:

```bash
pip install "molcrafts-mollog[logfire]"
```

## Building from source

```bash
git clone https://github.com/MolCrafts/mollog.git
cd mollog
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
ruff check .
pytest -q
```

The manual is built with `pip install -e ".[docs]"` followed by
`zensical build --strict`.

## Example

The root logger is configured once. Fields are passed as keyword arguments,
`bind()` returns a logger that carries fields on every call, and
`Context.scope()` adds fields to every record emitted inside the block. The
stdlib names `getLogger` and `setLevel` are used here to lower the level of a
third-party logger:

```python
import mollog
from mollog import Context, JSONFormatter, StreamHandler

handler = StreamHandler()
handler.set_formatter(JSONFormatter())
mollog.configure(level="INFO", handlers=[handler])
mollog.getLogger("httpx").setLevel(mollog.WARNING)

log = mollog.get_logger("md").bind(run_id="r-42")
with Context.scope("equilibrate", ensemble="nvt"):
    log.info("step finished", step=1000, temperature=298.2)
```

This writes one line to standard error:

```json
{"timestamp": "2026-12-08T10:50:58.450796+00:00", "level": "INFO", "logger_name": "md", "message": "step finished", "ensemble": "nvt", "scope": "equilibrate", "run_id": "r-42", "step": 1000, "temperature": 298.2}
```

A program that used `logging.basicConfig` keeps its format string:

```python
import mollog

mollog.basicConfig(
    level=mollog.INFO,
    format="%(asctime)s %(levelname)s %(name)s %(message)s",
)
mollog.info("service booted", port=8080)
```

## Capabilities

- Loggers
  - Named loggers in a dotted hierarchy, with propagation and per-logger
    levels
  - Levels: `TRACE`, `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`
  - Keyword fields on every call, and `bind()` for fields that persist
  - Exception and stack capture: `exception()`, `exc_info`, `stack_info`
  - Module-level functions that log to the root logger
- Context
  - `Context.bind()` and `Context.scope()`, stored in `contextvars` and
    therefore local to a thread or an asyncio task
  - Merge order: context fields, then bound fields, then the fields of the
    call
- Formatters
  - `TextFormatter`
  - `JSONFormatter`
  - `RichFormatter`: colored console output
  - `StdlibStyleFormatter`: `%(asctime)s`-style format strings
- Handlers
  - `StreamHandler` and `FileHandler`
  - `RotatingFileHandler`: rotation by size
  - `TimedRotatingFileHandler`: rotation by time interval
  - `QueueHandler` and `QueueListener`: emission on a background thread
  - `NullHandler` and `CaptureHandler`
  - Filters: `Filter`, `LevelFilter`
- Standard-library compatibility
  - `basicConfig` with the `logging.basicConfig` keywords, and `getLogger`
  - Level constants that are the `logging` integers, plus `TRACE`
  - Logger methods `setLevel`, `addHandler`, `removeHandler`, `isEnabledFor`,
    `hasHandlers`, `getEffectiveLevel`, `getChild`
  - Bridge from `logging`: `StdlibBridgeHandler`, `capture_stdlib_logging`,
    `release_stdlib_logging`
  - `set_level` on a named logger also sets the level of the `logging` logger
    of the same name
- Logfire
  - `configure_logfire` and `LogfireHandler`
  - `Logger.fire()`: dispatch to Logfire handlers only
  - `Context.scope()` opens a Logfire span when Logfire is configured
- Utilities
  - `configure()`: console and file destinations with separate levels and
    formatters
  - `Timer`: wall-clock timing of a block, logged on exit
  - `capture()`: collection of the records a logger emits, for tests
  - `shutdown()`: closing of all handlers

Log calls take keyword fields rather than the positional `%` arguments of
`logging`; `basicConfig` accepts `%`-style format strings only.

## Documentation

- [The manual](https://docs.molcrafts.org/mollog/) is the entry point.
- [Getting started](https://docs.molcrafts.org/mollog/getting-started/):
  migration from `logging`, handlers, bound fields, hierarchies and queues
- [Configuration](https://docs.molcrafts.org/mollog/configuration/): the root
  logger, the stdlib bridge and shutdown
- [Context propagation](https://docs.molcrafts.org/mollog/context/): fields
  scoped to a request or a task
- [Behavior](https://docs.molcrafts.org/mollog/behavior/): concurrency,
  reserved field names, rotation and shutdown semantics
- [Rich console](https://docs.molcrafts.org/mollog/rich/) and
  [Logfire](https://docs.molcrafts.org/mollog/logfire/): the two optional
  outputs
- [API reference](https://docs.molcrafts.org/mollog/api/) and
  [release notes](https://docs.molcrafts.org/mollog/release-notes/)
- [Issue tracker](https://github.com/MolCrafts/mollog/issues)

## Directory organization

- [`src/mollog`](src/mollog): The package; the public interface is what
  `mollog/__init__.py` exports
- [`tests`](tests): Unit tests of each module and integration tests
- [`docs`](docs): Sources of the manual

## Contributing

Contributions are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) describes the
setup, the local checks, the continuous-integration jobs and what a pull
request is expected to contain.

## License

mollog is distributed under the [BSD 3-Clause License](LICENSE).
