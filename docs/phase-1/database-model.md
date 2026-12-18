# Kommify Phase 1 — Proposed Database Model

**Status:** Design proposal only. No SQL has been applied.

## Design principles

- Preserve WACRM's schema where it is safe and useful.
- Replace the one-account-per-user assumption with many-to-many membership.
- Support multiple teams per tenant.
- Prepare for multiple WhatsApp numbers per tenant with configurable access.
- Keep PostgreSQL as the single source of truth.

## Existing WACRM tables to assess and retain

Retain/adapt accounts, profiles, account_invitations, contacts, conversations, messages, pipelines, deals, tags, automations and related tables where semantics remain suitable.

WACRM currently stores account and role information on profiles and limits a user to one account. Do not add a second account field. Introduce an authoritative membership relation and migrate helper functions and policies to use it.

## Proposed core tables

### accounts
Retain as the tenant table initially. Confirm fields for id, name, slug, status, created_by, created_at and updated_at. Status values should cover pending, active, suspended and archived.

### account_memberships
- id UUID primary key
- account_id UUID not null, references accounts
- user_id UUID not null, references the authenticated user/profile
- role: owner, admin, supervisor, agent or viewer
- status: invited, active, suspended or removed
- invited_by, joined_at, created_at, updated_at
- Unique account_id + user_id
- Indexes on user_id/status and account_id/status

An active account must always retain at least one active owner. Enforce this with transaction-safe workflows and integrity tests, not a simple row CHECK constraint.

### teams
- id, account_id, name, description, status, created_at, updated_at
- Tenant-scoped uniqueness for identifiers and optional team name.

### team_memberships
- account_id, team_id, membership_id
- Composite foreign keys ensure both team and membership belong to the same account.
- Unique team_id + membership_id.

### audit_logs
- id, account_id (nullable only for platform-level events), actor_user_id
- action, resource_type, resource_id
- metadata JSONB with explicit allowlist
- request_id, created_at
- Append-only for ordinary application roles.

## Later WhatsApp number model

### whatsapp_numbers
One row per connected Meta phone-number identity:
- id, account_id, provider (initially meta_cloud_api)
- waba_id, phone_number_id, display_phone_number
- business_name, verified_name, status
- encrypted access token or reference to a secrets manager
- server-side Meta app-secret binding
- access_mode: all_members or restricted
- created_at, updated_at

Use provider-scoped uniqueness for phone-number identity. Confirm exact uniqueness rules against Meta onboarding semantics before migration.

### whatsapp_number_team_access
- account_id, whatsapp_number_id, team_id
- Composite foreign keys enforce same-account ownership.
- Unique number/team grant.

### whatsapp_number_member_access
- account_id, whatsapp_number_id, membership_id
- Composite foreign keys enforce same-account ownership.
- Unique number/member grant.

Access semantics:
- all_members: active tenant members with the relevant messaging permission can access.
- restricted: access requires an explicit active team or member grant.
- Empty grants in restricted mode mean nobody gets ordinary access.
- Tenant-level permission is always required.
- Revoked membership overrides cached grants.
- Recommended: team grants and direct member grants are additive.

## Tenant-safe relationships

Use composite unique keys on account_id + id for tenant-owned parents. Child rows should reference both tenant and parent identity, e.g. conversations to WhatsApp numbers, messages to conversations, deals to pipelines and team memberships to teams.

Use exact current column names only after inventorying the pinned WACRM schema.

## Authorization helpers

Introduce or adapt helpers for:
- is_account_member(account_id, minimum_role)
- has_account_permission(account_id, permission)
- can_access_whatsapp_number(account_id, number_id, permission)
- is_account_team_member(account_id, team_id)

Use auth.uid() as identity source. SECURITY DEFINER functions must have a safe search_path, narrow grants, revoked public execution and tests for authenticated/anonymous contexts. Avoid recursive RLS dependencies.

## Migration approach

1. Inventory every reference to profile account/role columns and account helper functions.
2. Add membership/team/audit tables without dropping legacy fields.
3. Backfill memberships from valid legacy profile/account associations.
4. Report missing accounts, duplicate membership, invalid roles, orphan rows and accounts without owners.
5. Update helper functions and policies to use memberships.
6. Update server authorization and workspace selection.
7. Run cross-tenant negative tests.
8. Migrate WhatsApp configuration to a multi-number table in a later messaging-phase migration.
9. Keep legacy fields read-only during a compatibility window.
10. Remove legacy fields only after all code paths and recovery procedures are verified.

Do not execute these migrations before schema inventory and tests are complete.
