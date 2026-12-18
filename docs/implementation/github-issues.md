# Initial GitHub Issue Backlog

**Status:** Draft backlog only. Issues are not created by this document.

Create issues after the Phase 0 audit confirms the architecture and the owner approves Phase 1.

## Phase 0 audit

### P0 — Pin and audit WACRM starter
**Tasks:** Record commit SHA; map source modules; inspect schema, auth, RLS, Meta integration, tests, dependencies and deployment; run clean install/build/tests.  
**Acceptance:** Audit report includes file-path evidence, commands/results, risks and reuse recommendation.

### P0 — Review Chatwoot reuse boundaries
**Tasks:** Identify required inbox patterns and exact candidate paths; separate community and enterprise code; review dependencies and compatibility.  
**Acceptance:** Path-level reuse list with licence and attribution notes.

### P0 — Review Evolution API integration/licence
**Tasks:** Inspect official Cloud API path, webhook design, full licence and notices; exclude unofficial automation from production design.  
**Acceptance:** Adapter decision and written compliance checklist.

### P1 — Evaluate Pipecat for future voice
**Tasks:** Review runtime, transport integrations, licence, deployment and operational cost.  
**Acceptance:** Deferred architecture note; no voice implementation in early phases.

## Phase 1 foundation

### P0 — Establish repository engineering baseline
**Acceptance:** Formatting, lint, typecheck, tests, build and secret scanning run in CI.

### P0 — Implement tenant and membership model
**Acceptance:** Tenant lifecycle and membership authorization tests pass.

### P0 — Implement tenant RLS and isolation suite
**Acceptance:** Cross-tenant read/write, relationship, realtime and storage tests deny access.

### P1 — Add audit events and admin controls
**Acceptance:** Privileged actions are recorded with actor, tenant, timestamp and target.

## Later product phases

### P1 — CRM and Customer 360
Contacts, leads, companies, deals, activities, ownership, custom fields, deduplication and timeline.

### P1 — Official Meta Cloud API integration
Onboarding, phone mapping, webhook verification, idempotent inbound processing, outbound outbox and status callbacks.

### P1 — Shared team inbox
Assignment, teams, internal notes, collision handling, realtime and attachments.

### P2 — AI assistant and knowledge
Tenant-scoped context, suggestions, grammar correction, approval, audit and usage limits.

### P2 — Automation and campaigns
Workflow execution, consent/suppression, scheduling, throttling and analytics.

### P3 — Billing and Voice AI
Plans, metering, subscriptions; later evaluate Pipecat and telephony integration.

## Issue hygiene

Every implementation issue should include context, scope, non-goals, dependencies, acceptance criteria, test plan, security/privacy impact and rollback/migration notes. Assign priority and milestone only after sequencing review.
