# Open-Source Reuse Matrix

**Status:** Preliminary public-repository review. Not a completed source audit or legal opinion.

## Candidate matrix

| Project | Proposed use | Reuse posture | Key checks |
|---|---|---|---|
| [WACRM](https://github.com/ArnasDon/wacrm) | Primary starter candidate for CRM + WhatsApp workflows | Audit deeply; selectively retain or adapt | Current commit, source quality, Supabase schema/RLS, auth, Meta integration, tests, deployment, dependencies |
| [Chatwoot](https://github.com/chatwoot/chatwoot) | Shared inbox interaction patterns and selected community code | Prefer reference; selectively reuse only after path-level licence review | Community vs enterprise paths, Rails/Vue architecture, dependencies, attribution, compatibility |
| [Evolution API](https://github.com/EvolutionAPI/evolution-api) | WhatsApp adapter and integration architecture reference | Reference first; optional adapter only after compliance review | Exact licence text, notices, trademarks, provider mode, official Cloud API path; exclude unofficial session automation |
| [Pipecat](https://github.com/pipecat-ai/pipecat) | Future real-time voice agent framework | Later separate service | BSD-2-Clause obligations, integrations, deployment, latency, telephony and model costs |

## Reuse categories

### Reuse as-is
No module is approved for direct reuse yet. This requires source inspection, tests, dependency review and a clean build.

### Reuse after modification
Potential candidates include WACRM's tenant-aware CRM primitives, contact/pipeline models, conversation UI and Meta Cloud API integration, but only if they meet Kommify's requirements and pass security review.

### Architectural reference
- Chatwoot: inbox workflows, assignment, conversation states, agent collaboration and operational UX.
- Evolution API: provider abstraction and webhook/event patterns; production must use official Meta integration.
- Pipecat: future voice pipeline orchestration.

### Build independently
- Kommify's tenant subscription, plans, entitlements and usage metering.
- Product-specific Customer 360 and lead lifecycle.
- Tenant-safe role/permission matrix and audit requirements.
- Kommify-specific AI controls, prompt/version governance and usage accounting.
- Campaign consent, suppression, compliance and approval workflows.
- Provider onboarding, billing and tenant administration.

## WACRM source audit checklist

- [ ] Pin exact commit SHA and record audit date.
- [ ] Inspect complete source tree and app/module boundaries.
- [ ] Review package manifest, lockfile and transitive dependencies.
- [ ] Run clean install, lint, typecheck, tests and production build.
- [ ] Review Supabase migrations, schema, RLS and storage policies.
- [ ] Trace authentication, signup, invitation and tenant membership.
- [ ] Trace Meta OAuth/configuration, webhook verification and event mapping.
- [ ] Test inbound/outbound messaging, media and status callbacks.
- [ ] Review error handling, retries, idempotency and rate limits.
- [ ] Inspect secrets handling, logging and PII exposure.
- [ ] Review UI accessibility, responsive behavior and customization cost.
- [ ] Inventory all licences, notices, fonts, icons and assets.

## Important limitations

This matrix records a preliminary shortlist and reuse strategy. It does not assert that a specific module is safe, complete, secure or legally cleared for commercial redistribution. Final decisions must be tied to exact commits and file paths.
