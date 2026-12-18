# Kommify Phase 1 — Authorization and Access Matrix

**Status:** Proposed policy contract for implementation and testing.

## Authorization layers

Every protected operation must pass all applicable layers:
1. Authenticated Supabase identity.
2. Active tenant membership.
3. Tenant role/permission.
4. Resource scope (team, owner, assigned record or WhatsApp number).
5. PostgreSQL RLS and relational constraints.
6. Audit event for security-sensitive mutations.

UI visibility is never authorization. Direct API calls, server actions, database access through authenticated roles, storage, Realtime and background jobs must enforce equivalent boundaries.

## Tenant role matrix

| Capability | Owner | Admin | Supervisor | Agent | Viewer |
|---|---:|---:|---:|---:|---:|
| View workspace | Yes | Yes | Yes | Yes | Yes |
| Edit workspace settings | Yes | Yes | No | No | No |
| Invite/remove members | Yes | Yes | Assigned teams if enabled | No | No |
| Transfer ownership | Yes | No | No | No | No |
| Manage teams | Yes | Yes | Assigned teams | No | No |
| Manage integrations/secrets | Yes | Yes | No | No | No |
| Read CRM records | All | All | Team scope | Assigned/scope | Read scope |
| Edit CRM records | All | All | Team scope | Assigned/scope | No |
| Read conversations | Authorized numbers | Authorized numbers | Authorized numbers | Authorized numbers | Read scope |
| Send messages | Authorized numbers | Authorized numbers | Authorized numbers | Authorized numbers | No |
| View audit | Full | Read | Team scope | Own relevant events | No |
| Manage billing | Yes | Configurable | No | No | No |

Treat these as initial defaults. Implement stable permission identifiers and resource scopes, not scattered hard-coded role checks.

## WhatsApp number access modes

### all_members
All active tenant members with the required messaging permission may access the number.

### restricted
Only explicitly granted active teams and/or individual members may access it.

Resolution rules:
- A valid team grant OR direct member grant grants number scope.
- Tenant-level permission is still required.
- Suspended/removed membership always denies.
- Empty grants in restricted mode deny ordinary access.
- Owner/admin administrative access must be explicit and audited.
- Connecting a number must not silently make it visible to every tenant member.

CRM record access and WhatsApp number access are independent scopes. Access to a number does not automatically grant access to every linked lead/contact, and CRM access does not automatically grant message-send permission.

## API and server requirements

- Resolve active account from verified membership, not a body/query parameter.
- Authorize both the action and target resource on mutations.
- Validate parent/child tenant consistency.
- Background jobs re-check tenant, membership and resource status at execution.
- Webhook tenant resolution maps verified provider identifiers to a server-side connected number; never trust tenant ID from webhook body.
- Service-role operations require explicit authorization and audit.
- Never return plaintext provider secrets to browsers.

## Required RLS negative tests

- Anonymous access denied.
- Tenant A cannot read or mutate Tenant B rows.
- Cross-tenant parent/child references rejected.
- Agent cannot elevate own role or membership status.
- Viewer cannot mutate operational data.
- Suspended/removed member loses access.
- Supervisor cannot access unassigned teams.
- Restricted WhatsApp number without a grant is inaccessible.
- all_members number is available only to eligible active tenant members.
- Cross-tenant storage and Realtime access denied.
- Background job with forged tenant/resource identifiers rejected.

Run tests against PostgreSQL/Supabase behavior, not only mocked authorization helpers.

## Audit events

Record tenant create/suspend/archive; invitation create/accept/expire/revoke; membership role/status changes; team changes; owner transfer; number access changes; integration connect/disconnect and secret rotation; privileged support access; exports and deletion actions.

Never put tokens, app secrets, passwords, OTPs or full message bodies in audit metadata.
