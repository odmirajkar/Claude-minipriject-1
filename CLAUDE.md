# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Pydantic is a data validation library using Python type hints. V2 is a ground-up rewrite (~17x faster than V1) with a Rust core (`pydantic-core` subpackage using PyO3/maturin). The repo includes a full V1 compatibility layer at `pydantic/v1/`.

## Prerequisites

- Python 3.9+, managed via `uv`
- Rust (for `pydantic-core` and `make format`/`make lint-rust`)
- Install: `make install`

## Common Commands

```bash
make install              # Install package + deps + pre-commit hooks
make format               # Auto-format Python (ruff) and Rust (cargo fmt)
make lint                 # Lint Python (ruff) + Rust (clippy/rustfmt)
make typecheck            # Run type checking via pre-commit
make test                 # Run all tests (skips type-checker integration tests)
make testcov              # Run tests + generate HTML/LCOV coverage report
make all                  # Full CI: lint + typecheck + codespell + testcov
make clean                # Clear caches and build artifacts
make docs-serve           # Build and serve docs locally
```

**Run a single test:**
```bash
uv run pytest tests/test_main.py::TestClass::test_method -v
uv run pytest tests/test_config.py -k "test_name" -v
```

**Parallel test execution** (speeds up the full suite):
```bash
NUM_THREADS=4 make test
uv run pytest --parallel-threads 4
```

**Other test targets:**
```bash
make test-mypy                    # Mypy integration tests (requires --test-mypy flag)
make test-typechecking-pyright    # Pyright type-checking tests
make test-typechecking-mypy       # Mypy type-checking tests
make benchmark                    # Performance benchmarks
make test-no-docs                 # All tests except test_docs.py (faster)
```

## Code Style

- Line length: 120
- Formatter/linter: `ruff` (single quotes inline, double quotes multiline)
- Docstrings: Google convention (`pydocstyle = { convention = 'google' }`)
- Ruff excludes `pydantic/v1`, `tests/mypy`, and `tests/pydantic_core` — edits there don't need to conform
- `xfail_strict = true` in pytest — expected failures must actually fail
- Warnings are treated as errors in tests; use `filterwarnings` in `pyproject.toml` to suppress specific ones

## Architecture

### Python layer (`pydantic/`)

- **`main.py`** — `BaseModel` class; uses `ModelMetaclass` from `_internal/_model_construction.py`
- **`_internal/_generate_schema.py`** — largest file (~138KB); translates Python type hints + Pydantic config into `pydantic-core` schema objects; this is the central bridge between Python types and the Rust core
- **`_internal/_model_construction.py`** — `ModelMetaclass`, `complete_model_class()`, handles `__init__`/`__pydantic_core_schema__` setup
- **`_internal/_decorators.py`** — processes `@field_validator`, `@model_validator`, `@field_serializer`, etc.
- **`_internal/_generics.py`** — generic model and parameterized type support
- **`_internal/_discriminated_union.py`** — discriminated union resolution
- **`fields.py`** + **`_internal/_fields.py`** — `FieldInfo`, alias resolution, field collection
- **`config.py`** + **`_internal/_config.py`** — `ConfigDict` and config wrapping
- **`type_adapter.py`** — `TypeAdapter` for validating arbitrary types without a model
- **`json_schema.py`** — JSON Schema generation (~127KB)
- **`functional_validators.py`** / **`functional_serializers.py`** — decorator API for validators/serializers
- **`deprecated/`** — V1 backward-compat shims; excluded from coverage
- **`experimental/`** — pipeline API, arguments schema (unstable)
- **`plugin/`** — plugin system for schema customization hooks

### Rust layer (`pydantic-core/`)

A separate crate built with maturin/PyO3. The Python layer generates a schema dict that `pydantic-core` compiles into a fast validator/serializer. Key source directories:

- `src/validators/` — per-type validators (int, str, list, model, union, etc.)
- `src/serializers/` — per-type serializers
- `src/input/` — input abstraction (Python objects, JSON strings, dicts)
- `src/errors/` — validation error types

### Data flow

1. Model class is defined → `ModelMetaclass.__new__` calls `complete_model_class()`
2. `_generate_schema.py` walks type annotations and config → builds a core schema dict
3. `pydantic_core.SchemaValidator` (Rust) compiles the schema into a fast validator
4. On `.model_validate()` / `__init__` → Rust validator runs, returns validated data or raises `ValidationError`
5. On `.model_dump()` / `.model_dump_json()` → Rust serializer runs

### V1 compatibility

Full `pydantic.v1` namespace is maintained. The `pydantic/v1/` directory is a standalone copy of V1. Coverage and linting exclude it.
