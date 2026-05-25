# TLDR.md

## What this repo is

This repo is a monorepo containing multiple applications, shared packages, and workspace tooling. Apps are deployed independently, while shared packages provide UI, types, clients, and internal utilities.

Cross-package changes require extra care because a change in one package can affect several apps.

## Fastest safe path

1. Read `README.md` for workspace setup.
2. Inspect the workspace manifest at `package.json` and `pnpm-workspace.yaml`.
3. Identify the app or package you are changing under `apps/` or `packages/`.
4. Inspect that package's local README, source, and tests.
5. Inspect shared contracts in `packages/contracts/` before changing API shapes.
6. Read `docs/deploy.md` before changing deployment behavior.

## What matters most

- `apps/` contains deployable products.
- `packages/` contains shared libraries consumed by apps.
- Shared contracts must change with consumers.
- Generated clients are produced from contract sources.
- Root commands run broad validation; package commands are faster for local work.

## Safe entry points

Workspace:

- Root manifest: `package.json`
- Workspace config: `pnpm-workspace.yaml`
- Shared TypeScript config: `tsconfig.base.json`

Apps:

- `apps/web/`: customer-facing web app
- `apps/admin/`: internal admin app
- `apps/api/`: HTTP API service

Packages:

- `packages/ui/`: shared components
- `packages/contracts/`: API and event contracts
- `packages/client/`: generated API client
- `packages/config/`: shared tool configuration

## Do not touch casually

- `packages/contracts/`: public contract boundary; update consumers and tests.
- `packages/client/generated/`: generated from contracts; do not hand-edit.
- `apps/api/migrations/`: production data changes; read migration docs first.
- `.github/workflows/`: CI and release behavior.
- Deployment config: changes can affect multiple apps.

## How to validate changes

For a scoped package change:

```sh
pnpm --filter <package-name> test
pnpm --filter <package-name> typecheck
```

For cross-package changes:

```sh
pnpm test
pnpm typecheck
pnpm lint
pnpm build
```

Before opening a PR:

- Confirm generated files are updated from source.
- Run affected app tests.
- Note any deployment ordering.
- Note contract compatibility impact.

## Where deeper docs live

- Workspace setup: `README.md`
- Architecture: `docs/architecture.md`
- Contract changes: `docs/contracts.md`
- Migrations: `docs/migrations.md`
- Deployment: `docs/deploy.md`

## Common tasks

Change a shared type:

1. Update the source in `packages/contracts/`.
2. Regenerate clients.
3. Update affected apps and tests.
4. Run cross-package validation.

Add a UI component:

1. Add it under `packages/ui/src/`.
2. Add examples or stories if the repo uses them.
3. Use it from an app only through the package export.
4. Validate the UI package and affected app.

## Known traps

- Package-level tests may pass while an affected app fails to build.
- Generated client diffs can be large; inspect the source contract first.
- Similar scripts can have different scope depending on whether they run at root or package level.
