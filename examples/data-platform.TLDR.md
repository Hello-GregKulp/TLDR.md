# TLDR.md

## What this repo is

This repo is a data platform with ingestion jobs, API services, schema definitions, validation rules, background workers, dashboards, and security-sensitive data flows.

It handles production data. Changes to schemas, ingestion, retention, access control, and exports can affect downstream reporting, customers, and compliance obligations.

## Fastest safe path

1. Read `README.md` for local setup and service overview.
2. Inspect `docs/architecture.md` for the data flow map.
3. Inspect `schemas/` before changing payloads, warehouse models, or API responses.
4. Inspect `ingestion/` for source connectors and normalization.
5. Inspect `api/` for external and internal access patterns.
6. Inspect `workers/` for background processing and scheduled jobs.
7. Inspect `validation/` and `tests/fixtures/` before changing data rules.
8. Read `docs/security.md` before touching sensitive data paths.

## What matters most

- Schemas are contracts between ingestion, storage, APIs, dashboards, and exports.
- Validation failures should be observable and actionable.
- Background jobs must be idempotent or explicitly safe to retry.
- Dashboards should use curated models, not raw ingestion tables.
- Access control and data minimization are part of the product behavior.
- Retention and deletion paths must be handled deliberately.

## Safe entry points

- Architecture overview: `docs/architecture.md`
- Source connectors: `ingestion/connectors/`
- Normalization logic: `ingestion/normalize/`
- Schemas and contracts: `schemas/`
- API routes: `api/routes/`
- Workers and schedules: `workers/`
- Validation rules: `validation/`
- Dashboard models: `dashboards/models/`
- Test fixtures: `tests/fixtures/`

## Do not touch casually

- `schemas/`: contract changes affect ingestion, APIs, dashboards, and exports.
- `migrations/`: production data shape changes; require review and rollback plan.
- `workers/deletion/`: retention and deletion behavior; read `docs/security.md`.
- `api/authz/`: authorization boundary for data access.
- `exports/`: customer-visible data extracts and compliance-sensitive outputs.
- `dashboards/models/revenue/`: business-critical reporting logic.
- Secrets or credentials: never commit them; use documented secret management.

## How to validate changes

For ingestion or validation changes:

```sh
make test-ingestion
make test-validation
```

For API changes:

```sh
make test-api
make typecheck
```

For schema changes:

```sh
make validate-schemas
make test-contracts
```

Before opening a PR:

- Run tests for the changed subsystem.
- Confirm fixtures represent realistic edge cases.
- Document schema compatibility impact.
- Confirm sensitive fields are not newly exposed.
- Confirm retries, backfills, or migrations are safe.

## Where deeper docs live

- Architecture: `docs/architecture.md`
- Data contracts: `docs/schemas.md`
- Ingestion lifecycle: `docs/ingestion.md`
- Validation strategy: `docs/validation.md`
- Security and data handling: `docs/security.md`
- Backfills: `docs/backfills.md`
- Dashboard model ownership: `docs/dashboards.md`

## Common tasks

Add a source connector:

1. Add connector code under `ingestion/connectors/`.
2. Add normalization logic under `ingestion/normalize/`.
3. Add or update schema definitions.
4. Add fixtures for valid, missing, malformed, and duplicate records.
5. Validate ingestion, schemas, and contracts.

Change a schema:

1. Identify all producers and consumers.
2. Update the source schema.
3. Update validation rules and fixtures.
4. Update API, dashboard, or export consumers.
5. Document compatibility and migration impact.

Update a dashboard metric:

1. Find the curated model under `dashboards/models/`.
2. Check metric definition docs.
3. Add tests for edge cases.
4. Confirm no raw sensitive fields are exposed.

## Known traps

- Raw ingestion fields may contain sensitive data even when names look harmless.
- A schema change can pass local tests but break backfills or exports.
- Background jobs may retry automatically; non-idempotent changes can duplicate work.
- Dashboard queries may depend on historical behavior that is not obvious from the current model.
