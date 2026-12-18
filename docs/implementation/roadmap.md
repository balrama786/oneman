# Kommify Implementation Roadmap

**Status:** Proposed sequence. Phase 1 requires explicit approval after Phase 0 audit.

## Phase 0 — Discovery and open-source audit
**Goal:** Decide what to reuse and lock the initial architecture.

Deliverables:
- System architecture and technology decisions.
- Source-level WACRM audit with pinned commit.
- Chatwoot/Evolution/Pipecat path-level reuse and licence review.
- Dependency inventory and build/test evidence.
- Threat model and tenant isolation plan.
- Final folder/module structure and initial backlog.

Exit gate: written approval of starter, stack, data model direction and first implementation scope.

## Phase 1 — SaaS foundation
- Repository structure, coding standards and CI.
- Authentication and tenant lifecycle.
- Memberships, roles and permission checks.
- Tenant-aware schema, migrations and RLS.
- Audit log and secure file access.
- Staging environment, observability and backup plan.

Acceptance: automated cross-tenant negative tests pass across database, APIs, files and realtime.

## Phase 2 — CRM and Customer 360
- Contacts, leads, companies and deals.
- Lead source, owner, stage, status and activity timeline.
- Notes, tasks, reminders and custom fields.
- Search, filters, imports and deduplication.
- Customer 360 with tenant-scoped interaction history.

Acceptance: role-aware CRM workflows and auditable ownership changes work end-to-end.

## Phase 3 — Official WhatsApp integration
- Meta app/business onboarding and token storage.
- Phone-number/WABA mapping to tenant.
- Webhook verification and event normalization.
- Inbound text/media and delivery status processing.
- Outbound messages, templates, opt-out and error handling.

Acceptance: test-number flow passes webhook signature, idempotency, retry and tenant isolation tests.

## Phase 4 — Team inbox
- Conversation list and filters.
- Assignment, teams, internal notes and status.
- Multi-agent collision handling and presence.
- Search, attachments and message history.
- Realtime updates with authorization.

Acceptance: agents can collaborate without cross-tenant leakage or duplicate sends.

## Phase 5 — AI assistant
- Provider abstraction and tenant-level configuration.
- Suggested replies, grammar improvement and summarization.
- Knowledge retrieval with tenant isolation.
- Human approval and safe handoff.
- Usage metering and cost controls.

Acceptance: AI is optional, auditable and cannot bypass user permissions or send autonomously unless explicitly configured.

## Phase 6 — Automation and campaigns
- Visual or rule-based workflow builder.
- Triggers, conditions, delays and actions.
- Campaign segmentation, scheduling and suppression.
- Consent evidence, approvals and delivery analytics.
- Limits, throttling and failure recovery.

Acceptance: policy checks and opt-out suppression enforced before every send.

## Phase 7 — Billing and scale hardening
- Plans, entitlements, quotas and metering.
- Subscription lifecycle and payment integration.
- Tenant usage dashboards and invoice reconciliation.
- Performance, load, disaster recovery and support tooling.

## Phase 8 — Voice AI
- Evaluate Pipecat in a separate service.
- Telephony/SIP provider and number strategy.
- Consent, recording, disclosure and retention controls.
- Human transfer and call outcome synchronization with CRM.
- Load, latency and cost testing.

Voice AI is deliberately deferred until CRM, messaging, consent and operational foundations are stable.

## Delivery discipline

Each phase must have scoped issues, acceptance criteria, tests, migration/rollback notes, security review and a staging demonstration. Do not deploy to production or enable live customer messaging as part of Phase 0.
