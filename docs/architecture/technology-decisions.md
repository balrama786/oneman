# Kommify Technology Decisions

**Status:** Proposed decisions for Phase 0 review. Not an implementation authorization.

## Decision summary

| Area | Initial recommendation | Confidence / condition |
|---|---|---|
| Product shape | Modular monolith | High for initial launch |
| Frontend | Next.js, React, TypeScript | Retain if WACRM audit validates |
| UI | Tailwind CSS; shadcn/ui where compatible | Medium; inspect current components |
| Database | PostgreSQL | High |
| Auth | Supabase Auth initially if WACRM's model is sound | Conditional on audit |
| Data access | Supabase server-side client and SQL migrations initially | Conditional; avoid duplicate ORM |
| Tenant isolation | PostgreSQL RLS plus server-side authorization | Mandatory |
| Jobs | Durable queue + worker | Mandatory capability; vendor TBD |
| Realtime | Supabase Realtime initially if adequate | Conditional |
| WhatsApp | Official Meta Cloud API adapter | High; production requirement |
| Storage | Supabase Storage initially or S3-compatible service | Evaluate cost, access and portability |
| Voice | Separate Python/Pipecat service later | Later phase only |
| Deployment | Docker, CI, TLS reverse proxy | High-level direction |

## ADR-001: Start with a modular monolith

**Decision:** Build product modules in one deployable application initially. Keep clear module boundaries and provider interfaces.  
**Reason:** A small team can ship and operate this more safely than premature microservices.  
**Revisit when:** Independent scaling, release cadence, fault isolation or compliance boundaries justify extraction.

## ADR-002: Preserve WACRM's Next.js + Supabase baseline pending audit

WACRM's published metadata identifies Next.js and Supabase. Do not automatically replace it with NestJS + Prisma. First inspect source quality, schema, auth, RLS, migrations, tests, package versions and deployment. If viable, extend one database and one identity model. If not viable, document the specific failure and migration cost before choosing a replacement.

## ADR-003: PostgreSQL RLS is a required tenant boundary

Every tenant-owned table must have tenant-aware constraints and policies. Application authorization must also validate the user's active membership and role. RLS is not a substitute for server-side authorization, and server-side checks are not a substitute for RLS.

## ADR-004: Official WhatsApp API only in production

Use Meta's official Cloud API for production messaging. Keep transport behind an adapter so provider-specific payloads do not leak through CRM and inbox modules. Do not use unofficial WhatsApp Web/Baileys automation in production.

## ADR-005: Durable asynchronous processing

Webhook processing, outbound delivery, campaign scheduling and automation execution must survive process restarts. Use a durable queue or database-backed job pattern with retries, idempotency, observability and dead-letter handling. Select Redis/BullMQ only after comparing operational burden with the existing platform.

## ADR-006: Defer voice infrastructure

Voice AI is a later product phase. Pipecat may be evaluated as a separate Python service after core CRM and WhatsApp workflows are stable. Do not add voice dependencies to the initial runtime.

## Runtime compatibility note

The WACRM package metadata reviewed during preliminary research specifies Node.js >=22.12.0. The user's previously known Kommify VPS runtime was Node 20.20.2. Revalidate both versions before deployment; do not assume the old runtime can execute the candidate without an upgrade or isolated compatible runtime.

## Required validation before locking decisions

- Clean install with lockfile and supported Node version.
- Production build and automated tests.
- Schema and migration review.
- Auth and RLS policy review with cross-tenant negative tests.
- Webhook signature, retry and replay tests.
- Dependency and licence inventory.
- Deployment and backup/restore rehearsal.
- Cost and capacity estimate for expected tenant, agent and message volumes.
