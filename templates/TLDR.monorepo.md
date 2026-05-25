# TLDR.md

<!-- Template for multi-package repositories. Delete guidance comments after filling it in. -->

## What this repo is

This monorepo contains ...

Primary apps/packages:

- `apps/...`: ...
- `packages/...`: ...
- `tools/...`: ...

## Fastest safe path

1. Read `README.md` for workspace setup.
2. Inspect the workspace manifest: `...`.
3. Inspect the app or package you are changing.
4. Inspect shared contracts in `...`.
5. Inspect validation commands in `...`.
6. Read deployment or migration docs before touching production-sensitive paths.

## What matters most

- Package boundaries are enforced by ...
- Shared types/contracts live in ...
- Generated code comes from ...
- Deployable apps are ...
- Cross-package changes require ...

## Safe entry points

Workspace:

- Setup: `...`
- Root commands: `...`
- Shared config: `...`

Apps:

- `apps/...`: entry point `...`, tests `...`
- `apps/...`: entry point `...`, tests `...`

Packages:

- `packages/...`: public exports `...`, tests `...`
- `packages/...`: public exports `...`, tests `...`

## Do not touch casually

- `...`: generated or shared contract; regenerate from source instead.
- `...`: deployment path; read `...` first.
- `...`: migration or data boundary; requires review from ...
- `...`: public API surface; update consumers and tests together.

## How to validate changes

For a single package:

```sh
...
```

For cross-package changes:

```sh
...
```

Before opening a PR:

- Run affected tests.
- Confirm generated files are updated from their source.
- Confirm dependent apps or packages still build.
- Note any migrations, feature flags, or deployment ordering.

## Where deeper docs live

- Workspace setup: `...`
- Package ownership: `...`
- Architecture: `...`
- Testing: `...`
- Deployment: `...`
- Data or security boundaries: `...`

## Common tasks

Add a package:

1. Create it under `packages/...`.
2. Add workspace metadata in `...`.
3. Add tests in `...`.
4. Validate with `...`.

Change a shared contract:

1. Update the source contract in `...`.
2. Regenerate derived files with `...`.
3. Update affected consumers.
4. Run cross-package validation.

## Known traps

- ...
- ...

## Agent notes

- Prefer scoped changes in one app or package unless the task requires cross-package work.
- Surface dependency or ownership conflicts before editing multiple packages.
