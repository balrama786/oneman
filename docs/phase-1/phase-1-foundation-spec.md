# Kommify Phase 1 — SaaS Foundation Specification

**Status:** Technical specification; application implementation has not started.  
**Date:** 2026-12-18

## Objective

Build the secure multi-tenant foundation for Kommify's CRM, Customer 360, official WhatsApp inbox, AI assistance, automation, campaigns and billing.

## Confirmed product decisions

- A user may belong to multiple tenant workspaces.
- Each tenant may connect multiple WhatsApp Business phone numbers.
- Each number can be shared with eligible tenant members OR restricted to selected teams and/or individual members. Both access modes must be supported per number.
- Tenant membership and WhatsApp-number access are separate authorization decisions.
- WACRM is the primary starter candidate under a hybrid reuse strategy.

## Technical baseline

Retain WACRM's Next.js + Supabase/PostgreSQL architecture unless a concrete audit finding requires a change.

- Next.js App Router, React and TypeScript.
- Supabase Auth for identity and sessions.
- PostgreSQL as the single source of truth.
- PostgreSQL RLS plus server-side authorization.
- Supabase Storage with tenant-scoped policies.
- Supabase Realtime only with verified channel authorization.
- Durable asynchronous processing for webhooks and outbound messaging in the later messaging phase.
- Official Meta WhatsApp Cloud API only for production.
- Node.js 22.12.0 or newer; pin runtime consistently in local development and CI.

Do not introduce NestJS, Prisma, Redis/BullMQ, Socket.IO or microservices in Phase 1 without a documented technical reason.

## Phase 1 scope

1. Repository and CI engineering baseline.
2. Authentication/session integration review.
3. Tenant lifecycle and active-workspace selection.
4. Many-to-many user-to-tenant memberships.
5. Tenant roles and permission checks.
6. Teams and team memberships.
7. Tenant-aware schema, constraints and RLS.
8. Security audit events.
9. Tenant-scoped storage authorization.
10. Cross-tenant negative tests.
11. Staging configuration, migration and backup/restore runbooks.

## Out of scope

- Full CRM/Customer 360 implementation.
- WhatsApp number onboarding, live message sending or campaigns.
- AI assistant, voice AI and workflow builder.
- Subscription checkout or payment collection.
- Production deployment and customer-data migration.
- Destructive removal of WACRM legacy account/profile fields before a verified compatibility and rollback period.

## Core domain

Retain WACRM's accounts table as the tenant/workspace table initially to reduce migration risk. Introduce:

- account_memberships: user, account, role, status, invitation provenance.
- teams: tenant-owned teams.
- team_memberships: links active tenant memberships to teams.
- audit_logs: append-oriented security and administrative events.

Design for later messaging entities:

- whatsapp_numbers: one row per connected Meta phone-number identity.
- whatsapp_number_team_access: team-level grants.
- whatsapp_number_member_access: direct member grants.
- conversations and messages: tenant- and number-scoped relationships.

## Initial tenant roles

| Role | Workspace | Teams | CRM/inbox | Integrations | Audit |
|---|---|---|---|---|---|
| owner | Full | Full | Full | Full | Full |
| admin | Manage | Full | Full | Manage | Read |
| supervisor | Limited | Assigned teams | Team-scoped | None | Team-scoped |
| agent | None | Own membership | Assigned/authorized | None | Own relevant events |
| viewer | Read | None | Read-only scoped | None | None |

Use stable permission identifiers and resource scopes rather than scattering role-name comparisons through UI code.

## Security invariants

- Never trust account/tenant ID, role, team ID, number ID or owner ID supplied by the browser without server-side validation.
- Enable RLS on every tenant-owned table; default deny.
- Use composite constraints to prevent cross-tenant parent/child references.
- Keep service-role credentials server-only; explicitly authorize every privileged operation.
- Apply the same boundaries to APIs, storage, Realtime, exports and background jobs.
- Revalidate tenant/resource ownership when queued work executes.
- Invitation tokens must be single-use, expiring, hashed at rest and bound to the intended tenant and identity.
- Membership revocation must affect subsequent requests and subscriptions.
- Audit metadata must never contain tokens, passwords, app secrets, OTPs or full sensitive message bodies.

## Phase 1 exit criteria

1. Users can create/join and switch between workspaces.
2. Roles and team membership are enforced in server code and RLS.
3. Cross-tenant read/write attempts fail across all tenant-owned data.
4. Cross-tenant relationships, storage, Realtime and job paths are tested.
5. Invitation expiry, reuse, revocation and role changes are tested.
6. Membership, role, team and tenant administration generates audit events.
7. Migrations have documented recovery/rollback procedures.
8. CI passes from a clean checkout on the pinned Node runtime.
9. Staging backup restoration is rehearsed.
10. No unresolved critical/high security issue remains without an explicitly accepted mitigation.

This specification authorizes planning and reviewed implementation work only. It does not authorize production deployment, live Meta messaging or destructive data migrations.
