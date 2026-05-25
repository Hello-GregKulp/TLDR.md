# TLDR.md

## What this repo is

This repo is a Python library intended for use by other applications. It exposes a small public API, includes tests and examples, and publishes package metadata for distribution.

Compatibility matters. Changes to exported names, return types, exceptions, or default behavior can break downstream users.

## Fastest safe path

1. Read `README.md` for purpose and usage examples.
2. Inspect `pyproject.toml` for package metadata and tool configuration.
3. Inspect `src/example_package/__init__.py` for public exports.
4. Inspect `src/example_package/` for implementation modules.
5. Inspect `tests/` for expected behavior and edge cases.
6. Inspect `docs/` before changing public examples.

## What matters most

- Public API is defined by package exports and documented examples.
- Internal modules can change more freely than exported functions/classes.
- Tests should cover behavior, not implementation details.
- Exceptions and validation behavior are part of the user contract.
- Type hints are maintained for library consumers.

## Safe entry points

- Package metadata: `pyproject.toml`
- Public exports: `src/example_package/__init__.py`
- Core implementation: `src/example_package/core.py`
- Exceptions: `src/example_package/errors.py`
- Tests: `tests/`
- Docs examples: `docs/`

## Do not touch casually

- `src/example_package/__init__.py`: changes public import paths.
- `pyproject.toml`: affects packaging, supported Python versions, and build behavior.
- `docs/examples/`: examples may be copied by users.
- Serialized fixtures in `tests/fixtures/`: update intentionally and document why.

## How to validate changes

```sh
python -m pytest
python -m mypy src
python -m ruff check .
python -m build
```

Before changing public behavior:

- Add or update tests.
- Update README or docs examples.
- Note compatibility impact in the PR.

## Where deeper docs live

- Usage examples: `README.md`
- API docs: `docs/api.md`
- Release process: `docs/release.md`
- Compatibility policy: `docs/compatibility.md`

## Common tasks

Add a public function:

1. Implement it in the appropriate module under `src/example_package/`.
2. Export it from `src/example_package/__init__.py`.
3. Add tests for normal and invalid inputs.
4. Add a docs or README example.
5. Run tests, typecheck, lint, and build.

Change validation behavior:

1. Find existing tests for invalid inputs.
2. Update exceptions and messages intentionally.
3. Check docs examples for changed behavior.

## Known traps

- A helper may be imported by users even if it looks internal. Check exports and docs.
- Test fixtures may encode compatibility expectations.
- Packaging changes can pass unit tests but fail distribution builds.
