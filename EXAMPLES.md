# Examples

The `examples/` directory contains realistic TLDR.md files for common repository shapes. They are generic on purpose. Copy patterns, not names.

## React app

`examples/react-app.TLDR.md` demonstrates a frontend application with routes, components, API clients, state, tests, and build validation.

Use it when your repo has:

- a browser app
- route-level entry points
- reusable UI components
- generated API types or client code
- visual or interaction risks

## Python library

`examples/python-lib.TLDR.md` demonstrates a package intended for import by other code. It emphasizes public API boundaries, tests, type hints, docs, packaging metadata, and compatibility.

Use it when your repo has:

- a package export surface
- unit tests and fixtures
- documentation examples
- release-sensitive behavior

## Monorepo

`examples/monorepo.TLDR.md` demonstrates a repository with multiple apps, packages, shared tooling, and ownership boundaries.

Use it when your repo has:

- multiple deployable apps
- shared packages
- workspace commands
- cross-package dependencies
- generated code or shared contracts

## Data platform

`examples/data-platform.TLDR.md` demonstrates a platform with ingestion, APIs, schemas, validation, background jobs, dashboards, and security-sensitive data flows.

Use it when your repo has:

- pipelines or ingestion jobs
- data contracts and schemas
- background workers
- dashboards or reporting layers
- privacy, retention, or access-control boundaries

## How to use examples

Start with the example closest to your repo, then delete anything that is not true. A useful TLDR.md should describe observed facts, not the architecture you wish the repo had.

If a section is uncertain, mark it as uncertain and ask a maintainer to verify it.
