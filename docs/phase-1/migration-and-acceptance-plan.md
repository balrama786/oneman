# Kommify Phase 1 — Migration, Testing and Delivery Plan

**Status:** Proposed execution plan. No migrations have been applied.

## 1. Pre-implementation inventory

Before writing SQL:
- Pin the exact WACRM commit imported into Kommify.
- Inventory tables, columns, indexes, foreign keys, triggers, functions, grants and RLS policies.
- Search all application references to profile account/role fields and account helper functions.
- Map tenant-owned tables and parent/child relationships.
- Record row counts and constraints in a disposable database.
- Confirm Supabase CLI and local migration workflow.

## 2. Safe migration sequence

### A — Additive foundation
Add membership, team, team-membership and audit tables. Add indexes and constraints. Keep legacy profile account/role fields intact.

### B — Membership backfill
Backfill membership rows from valid legacy profile/account pairs. Produce an exception report for missing accounts, duplicates, invalid roles, inactive users and accounts without an active owner. Never silently discard or guess records.

### C — Membership-aware authorization helpers
Introduce helpers with safe execution privileges. Keep legacy helpers only during a controlled compatibility window if required.

### D — RLS transition
Update policies table-by-table to use active memberships and permission helpers. Test each operation using real authenticated test identities. Do not broadly replace policies without per-table tests.

### E — Application workspace selection
Update server-side account resolution, workspace switching, invitations and role/team administration. Arbitrary account IDs are never proof of membership.

### F — Legacy deprecation
After code and tests no longer depend on legacy profile account/role fields, make them read-only, monitor, then remove in a later release with verified recovery.

WhatsApp number tables and conversion from the legacy single-row configuration belong to the later WhatsApp phase, not Phase 1.

## 3. Required tests

### Identity and membership
- User without membership cannot access tenant data.
- One user can belong to two tenants and switch workspace.
- Membership roles are independent per tenant.
- Invitation is single-use, expires and cannot be redeemed by another identity.
- Removing/suspending membership revokes access.
- Account cannot be left without an active owner.

### Tenant isolation
- Read/write isolation for every tenant-owned table.
- Cross-tenant foreign-key references rejected.
- Views, RPCs and SECURITY DEFINER functions do not bypass RLS.
- Storage and Realtime isolation.
- Exports and jobs remain tenant-scoped.

### Teams and resource scope
- Team membership is tenant-bound.
- Supervisor cannot access unassigned teams.
- Agent cannot elevate permissions through direct requests.
- Restricted-number grants deny by default (test when number module is implemented).

### Operations
- Representative legacy fixture migrates successfully.
- Migration deployment is safe under the chosen migration framework.
- Backup restore yields a usable staging database.
- Clean install, lint, typecheck, tests and production build pass.

## 4. CI and release gates

Pull requests must pass pinned Node runtime, deterministic npm ci, formatting, lint, TypeScript, unit/integration tests, SQL migration validation, RLS negative tests, production build, dependency review and secret scanning.

Never disable or weaken RLS to make a test pass.

## 5. Implementation order

1. Pin/import starter and establish a clean baseline.
2. Configure local Supabase and reproducible migrations.
3. Add membership/team/audit schema.
4. Backfill and verify legacy memberships.
5. Implement membership-aware authorization helpers.
6. Migrate RLS policies in small batches.
7. Implement workspace selection, invitations, roles and teams.
8. Add isolation tests and CI gates.
9. Configure staging, secrets, backups and runbooks.
10. Complete security review and Phase 1 acceptance sign-off.

## Definition of done

Phase 1 is complete only when the foundation specification's exit criteria pass. A green upstream WACRM CI run is not sufficient evidence for modified Kommify code.
