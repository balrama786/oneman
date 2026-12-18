# Kommify System Architecture

**Status:** Phase 0 proposal; implementation not authorized until approval.  
**Date:** 2026-12-18

## 1. Product scope

Kommify is a commercial, multi-tenant WhatsApp CRM and AI communication SaaS. The intended product includes tenant workspaces, CRM and Customer 360, official WhatsApp Cloud API connectivity, a multi-agent inbox, multiple phone numbers per tenant, AI assistance, workflow automation, campaigns, usage controls and a later voice-AI capability.

## 2. Architecture principles

- One product and one authoritative operational data model.
- Tenant isolation is a security boundary, not merely a UI filter.
- Official Meta WhatsApp Cloud API is the production WhatsApp transport.
- Prefer a modular monolith initially; extract services only for a demonstrated scaling, reliability or isolation need.
- Keep provider-specific code behind adapters.
- Make webhook processing and outbound delivery durable, idempotent and observable.
- Do not expose privileged database or provider credentials to browsers.
- Treat open-source reuse as conditional on source, dependency and licence review.

## 3. Proposed logical architecture

```text
Web / Mobile Browser
        |
Next.js application (UI, server routes/actions)
        |
Application modules
  |-- Identity, tenants, memberships, RBAC
  |-- CRM: leads, contacts, companies, deals, activities
  |-- Customer 360
  |-- Conversations, inbox, assignments
  |-- WhatsApp provider adapter (Meta Cloud API)
  |-- AI assistant and policy layer
  |-- Automation and campaign orchestration
  |-- Billing, plans, metering
        |
PostgreSQL / Supabase (single source of truth)
  |-- RLS, constraints, migrations
  |-- Storage
  |-- Realtime where appropriate
        |
Durable jobs / queue / worker
  |-- webhook normalization and processing
  |-- outbound message delivery and retries
  |-- campaign scheduling
  |-- automation execution
  |-- usage aggregation
        |
External providers: Meta, AI model providers, email/SMS,
payments and later voice infrastructure
```

## 4. Starter baseline and target stack

WACRM's published project metadata describes a Next.js + Supabase implementation. The safest initial approach is to audit and retain that stack if its source proves suitable. Do not add a second authentication system, database or ORM merely to match a preferred diagram.

The requested long-term target has also considered NestJS, Prisma, Redis/BullMQ and Socket.IO. These are **options, not approved Phase 0 decisions**. Introduce them only where an audit or measured requirement justifies the operational complexity. A modular Next.js server layer and Supabase/PostgreSQL may be sufficient for the first production phases.

## 5. Data ownership

PostgreSQL is the authoritative store for tenants, users/memberships, CRM records, conversations, messages, assignments, integrations, automations, audit events and billing records. Supabase Auth may own authentication identities if retained after audit. External providers remain authoritative for their own delivery and account state; store provider IDs and synchronized status locally.

Every tenant-owned record must be associated with a tenant. Cross-tenant access must be denied by database policy and server authorization. Global reference data must be explicitly distinguished from tenant-owned data.

## 6. Messaging flow

1. Meta sends a webhook to a verified endpoint.
2. The endpoint validates the request signature and records the delivery idempotently.
3. A durable job is queued; the HTTP handler returns promptly.
4. A worker resolves the connected business phone number to a tenant integration.
5. The worker normalizes the event and persists the message/status update.
6. Realtime notifies authorized workspace members.
7. Outbound messages are created in an outbox, checked against permissions and WhatsApp policy, then sent through the Meta adapter.
8. Delivery callbacks update the message state. Retry only transient failures, with bounded backoff and deduplication.

## 7. Reliability and operations

- Separate webhook receipt from asynchronous processing.
- Use idempotency keys and unique provider event/message identifiers.
- Use a transactional outbox for reliable outbound delivery.
- Define retry, dead-letter and replay procedures.
- Add structured logs, correlation IDs, metrics and alerting.
- Back up PostgreSQL and test restoration.
- Keep secrets in a managed secret store or protected server environment.
- Use staging and production environments with separate credentials and provider apps.

## 8. Deployment direction

Containerize reproducible services. Deploy behind TLS termination and a reverse proxy. CI should run formatting, lint, type checks, unit tests, migration checks and build validation. Production deployment, domain changes and live Meta credentials are outside Phase 0.

## 9. Architecture decisions still open

- Whether WACRM's current data model and Supabase Auth can be extended safely.
- Whether a separate NestJS API is needed and at what milestone.
- Queue technology and worker hosting.
- Realtime transport and presence strategy.
- Storage provider and retention policy.
- Billing/payment provider and metering model.
- AI provider abstraction, data retention and tenant controls.
- Regional hosting, recovery objectives and compliance obligations.

These decisions require source audit, load assumptions, threat modelling and cost estimates before implementation.
