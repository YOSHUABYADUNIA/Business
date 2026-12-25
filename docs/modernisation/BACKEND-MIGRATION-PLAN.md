# BUSINESS — Backend modernization plan

Status: Phase 1 / preparation  
Target branch: `modernisation/backend-supabase`  
Baseline branch: `main`  
Baseline commit: `2805b08d3faebbb8a8e734f4c65a925185beb7bc`

## 1. Non-negotiable migration rules

1. Keep the current `main` branch and GitHub Pages deployment unchanged until a reviewed release is approved.
2. Do not delete, rename, or overwrite the current `index.html`, PWA assets, or local persistence implementation during the foundation phase.
3. Keep `business_pwa_data_v2` as a supported legacy import format.
4. Before any cloud migration, export a JSON backup from every active browser/device and retain the original files unchanged.
5. Never import data directly into production before schema validation, duplicate detection, reconciliation, and a restore test.
6. Never put a Supabase service-role/secret key in browser code, Git history, or public environment variables.
7. Enable Row Level Security on every exposed tenant/business table and test cross-tenant isolation.
8. Do not change accounting calculations or posting rules as part of backend plumbing; add regression tests first.

## 2. Current baseline (verified from repository)

- The application is a static PWA served from `index.html`.
- The current main branch commit is `2805b08d3faebbb8a8e734f4c65a925185beb7bc`.
- The main application file is approximately 680 KB and contains the application logic.
- Business data is loaded from and saved to browser `localStorage` under `business_pwa_data_v2`.
- Theme preference is stored separately under `business_theme`.
- The state includes entity details, exchange rates, groups, members/projects, business plan/planning, accounting, inventory, resources, cash movements, stock, clients, suppliers, receivables, payables, budgets, commercial records, and projections.
- JSON export/import already exists and must remain available during migration.
- The current PWA service worker caches the application shell for offline access.

## 3. Target backend principles

- Supabase PostgreSQL is the system of record for synchronized multi-user data.
- Supabase Auth identifies users; organization membership and database policies determine access.
- Each business/customer workspace is a tenant represented by an organization.
- Tenant-owned records carry an `organization_id` and are protected by RLS.
- Roles and permissions are managed in database-controlled membership records, never trusted from user-editable profile metadata.
- Audit events record sensitive business actions and important financial changes.
- Monetary values use fixed-precision numeric database types and explicit currency codes; do not use floating-point database columns for money.
- Financial journal entries must preserve balanced debit/credit invariants and traceability.
- Offline support remains a first-class requirement: local persistence and an outbox are retained until synchronization is proven.

## 4. Proposed foundation entities

Initial foundation only; detailed domain tables will be designed after the current state model and accounting invariants are mapped.

- `organizations`: business workspace, legal identity, base currency, locale, timezone, lifecycle status.
- `profiles`: user-facing profile linked to `auth.users`.
- `organization_members`: membership, status, invitation metadata, role assignment.
- `roles` and `permissions`: controlled authorization vocabulary.
- `audit_logs`: actor, tenant, action, target type/id, timestamp, safe metadata.
- `migration_batches`: import batch, source format/version, checksum, status, counts, validation summary.
- `migration_records`: per-record mapping/status/error details for resumable imports.
- `sync_operations`: idempotent client operations/outbox tracking, conflict and retry metadata.

All tenant tables must have explicit foreign keys, indexes, timestamps, constraints, RLS policies, and documented deletion/retention behavior.

## 5. Migration sequence

### Stage A — protect and map
- Preserve the current branch and deployment.
- Inventory every state collection and its identifiers/relationships.
- Capture representative legacy JSON exports with sensitive values removed for test fixtures.
- Define reconciliation totals for cash, bank, inventory, receivables, payables, and accounting journals.

### Stage B — provision Supabase safely
- Confirm the dedicated BUSINESS Supabase project and organization.
- Inspect project status, region, existing tables, migrations, Auth settings, and security findings.
- Do not reuse the unrelated Congregation or TRUSTA Supabase projects.
- Establish development/staging before production data is imported.

### Stage C — identity and tenant foundation
- Configure Auth and profile provisioning.
- Add organizations and memberships.
- Implement RLS and test unauthorized and cross-tenant access.
- Keep privileged keys server-side only.

### Stage D — import pipeline
- Build a versioned importer for `business_pwa_data_v2`.
- Validate and normalize records before writing.
- Use deterministic/idempotent import keys and transaction boundaries.
- Produce an import report and reconciliation differences.
- Preserve the source JSON and provide rollback/restore procedures.

### Stage E — incremental synchronization
- Keep local-first behavior while introducing a durable outbox.
- Sync only after authentication and tenant selection.
- Handle retries, duplicate submissions, offline edits, and conflicts explicitly.
- Do not switch reads to cloud until parity and restore tests pass.

### Stage F — domain migration
Migrate in controlled groups: organization settings and reference data; contacts and groups; products and stock; cash and banking; invoices and receivables/payables; accounting journal and financial statements; planning, projects, HR, and reporting.

## 6. Definition of done for the first backend milestone

- Dedicated BUSINESS Supabase project identified and healthy.
- Existing Supabase projects are not modified.
- GitHub modernization branch is isolated from `main`.
- Schema and authorization model reviewed before deployment.
- No production data has been migrated without a validated export and restore test.
- Existing PWA continues to run and save locally.
- Security review confirms RLS coverage and tenant isolation.

## 7. Required user inputs before provisioning

- Confirm the Supabase organization in which the dedicated BUSINESS project should be created.
- Confirm whether a dedicated BUSINESS Supabase project already exists but is not connected, or whether a new project should be created.
- Confirm the intended initial workspace name and primary operating country/currency if different from the current Burundi/BIF defaults.

Do not commit secrets, access tokens, database passwords, or private customer data to this repository.
