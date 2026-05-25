# TLDR.md

## What this repo is

This repo is a React web application for an authenticated product dashboard. It uses route-level pages, shared UI components, typed API clients, and browser-focused tests.

The app is user-facing. Changes to routing, auth state, data fetching, and forms can affect production behavior.

## Fastest safe path

1. Read `README.md` for local setup and environment variables.
2. Inspect `src/main.tsx` for the app bootstrap.
3. Inspect `src/routes/` for page-level structure.
4. Inspect `src/api/` for server communication and generated types.
5. Inspect `src/components/` for shared UI patterns.
6. Inspect `tests/` or `src/**/*.test.*` before changing behavior.

## What matters most

- Routes own page composition; shared components should stay reusable.
- API calls should go through `src/api/`, not ad hoc `fetch` calls in components.
- Auth and session state are centralized; avoid duplicating it in local component state.
- Generated API types should be regenerated from the API schema, not hand-edited.
- UI changes should preserve loading, empty, error, and permission states.

## Safe entry points

- App bootstrap: `src/main.tsx`
- Route definitions: `src/routes/`
- Shared layout: `src/layouts/`
- API clients: `src/api/`
- Components: `src/components/`
- Tests: `tests/` and `src/**/*.test.*`

## Do not touch casually

- `src/api/generated/`: generated client/types; regenerate from schema.
- `src/auth/`: login, token refresh, and permission boundaries.
- `src/routes/admin/`: privileged workflows; verify authorization behavior.
- `public/`: static assets may be cached by clients.
- Build or deployment config: can affect production asset paths.

## How to validate changes

```sh
npm test
npm run typecheck
npm run lint
npm run build
```

For UI behavior changes, also run the app locally and check:

- loading state
- empty state
- error state
- narrow viewport
- keyboard navigation for changed controls

## Where deeper docs live

- Local setup: `README.md`
- API schema workflow: `docs/api.md`
- UI conventions: `docs/ui.md`
- Auth model: `docs/auth.md`
- Deployment: `docs/deploy.md`

## Common tasks

Add a route:

1. Add the route module under `src/routes/`.
2. Use shared layout and navigation patterns.
3. Fetch data through `src/api/`.
4. Add tests for loading, success, and error states.
5. Validate with test, typecheck, lint, and build.

Update an API-backed view:

1. Check the API type in `src/api/`.
2. Update component behavior.
3. Add or update fixtures.
4. Confirm error and permission states.

## Known traps

- Some pages look similar but use different permission checks.
- Generated API files may appear editable, but manual edits will be overwritten.
- Route-level loaders may be the real source of data, not the visible component.
