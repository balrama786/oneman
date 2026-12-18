# Tenant Security Design

**Status:** Mandatory design requirements; implementation pending.

## 1. Security objective

A user belonging to one Kommify workspace must never read, modify, infer or receive realtime events, files, messages or exports belonging to another workspace unless an explicitly authorized platform-level role and audited support workflow permits it.

## 2. Identity and membership

- A user identity is distinct from a tenant membership.
- Users may belong to multiple tenants; each request must resolve an active tenant membership.
- Roles and permissions are scoped to a tenant.
- Never trust tenant_id, role, owner_id or integration_id supplied by the browser without server-side verification.
- Invitation acceptance must be bound to a verified identity and expiring token.
- Revocation must invalidate sessions/authorization promptly.

## 3. Tenant data model

Every tenant-owned table should include tenant_id and appropriate constraints. Examples: contacts, leads, companies, deals, conversations, messages, notes, tasks, campaigns, automations, integrations, templates, files and audit events.

Use composite unique keys and foreign keys where needed, e.g. (tenant_id, id), so a child row cannot reference a parent from another tenant. Provider identifiers should be unique within the correct provider/account scope.

Global tables (e.g. public metadata) must be explicitly identified and must not contain tenant secrets or customer records.

## 4. PostgreSQL Row-Level Security

- Enable RLS on every tenant-owned table.
- Default-deny policies; grant only required operations.
- Resolve tenant membership from trusted database identity/context, not an arbitrary request parameter.
- Test SELECT, INSERT, UPDATE and DELETE isolation for every role.
- Test joins, views, RPC functions, storage objects, realtime subscriptions and exports.
- Avoid SECURITY DEFINER functions unless reviewed and narrowly scoped.
- Service-role credentials bypass RLS; keep them server-only and wrap their use in explicit tenant authorization.

## 5. Application authorization

Use centralized authorization helpers and deny-by-default permissions. Check tenant membership and resource ownership on every server route, server action, background job and export. Re-check authorization when a job executes; queued payloads are not proof of permission.

## 6. Realtime and files

Realtime channels must be tenant-scoped and authorized. Do not publish private content on globally subscribable channels. Storage paths should include tenant scope and use policies that verify membership; random object keys alone are not access control.

## 7. Integrations and webhooks

Map inbound Meta phone-number/business-account identifiers to a verified tenant integration on the server. Do not accept tenant_id from webhook payloads as the source of truth. Verify webhook signatures, store raw event metadata safely, deduplicate events and restrict replay tooling.

## 8. Audit and support access

Record security-relevant actions: login/session changes, invitations, role changes, exports, integration changes, message actions, billing changes and privileged support access. Support access must be time-bound, least-privilege, approved and auditable.

## 9. Required negative tests

- Tenant A cannot fetch Tenant B record by guessed ID.
- Tenant A cannot attach a child row to Tenant B parent.
- Tenant A cannot subscribe to Tenant B realtime channel.
- Tenant A cannot download Tenant B file or export.
- A revoked member cannot continue using stale permissions.
- A job queued for Tenant A cannot be redirected to Tenant B by payload tampering.
- Webhook events cannot be assigned to another tenant by manipulating body fields.
- A role lacking permission cannot perform the action through API, UI or direct request.

## 10. Release gate

No production release until RLS and authorization tests pass for all tenant-owned data paths, including storage, realtime, background jobs and admin/support functions.
