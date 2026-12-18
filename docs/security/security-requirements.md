# Kommify Security Requirements

**Status:** Baseline requirements for design and implementation.

## 1. Application security

- Enforce HTTPS and secure cookie settings.
- Protect state-changing requests against CSRF where applicable.
- Validate and normalize all external input; use parameterized database access.
- Apply output encoding and safe rendering for user-generated content.
- Rate-limit authentication, OTP/invitation, webhook and message-send endpoints.
- Use secure password/session policies supported by the selected identity provider.
- Protect against account enumeration and brute force.
- Apply least-privilege access to internal services and deployment accounts.

## 2. Secrets and configuration

- Never commit API tokens, Meta app secrets, Supabase service-role keys, database passwords, private keys or production .env files.
- Use environment-specific secrets with rotation procedures.
- Keep privileged keys server-side only.
- Redact secrets and message content from logs by default.
- Scan commits and CI artifacts for leaked credentials.

## 3. WhatsApp and messaging

- Use official Meta Cloud API in production.
- Verify webhook authenticity and subscribe only to required events.
- Enforce tenant ownership of phone-number IDs and WABA mappings.
- Respect opt-in, template category, quality, rate and messaging-window rules applicable to Meta accounts.
- Implement opt-out/suppression and consent evidence.
- Prevent duplicate sends using idempotency and an outbox.
- Keep provider errors and delivery states observable without leaking tokens.

## 4. Data protection and privacy

- Classify personal data and define purpose, lawful basis/consent where applicable, retention and deletion.
- Minimize collected data and restrict access by role.
- Provide tenant-scoped export, correction and deletion workflows where legally required.
- Define backup retention and deletion limitations transparently.
- Encrypt data in transit and use encryption at rest offered by infrastructure providers.
- Establish incident response, breach assessment and notification procedures.
- Do not send customer message content to AI providers without tenant-configured controls and appropriate disclosure/contractual basis.

## 5. AI safety and governance

- Treat inbound messages, attachments and retrieved content as untrusted input.
- Prevent prompt injection from granting tools or bypassing tenant authorization.
- AI must not send messages or trigger consequential actions without configured permission and approval.
- Keep tenant-specific knowledge and retrieval isolated.
- Record model/provider, prompt version, tool calls, approvals and usage where appropriate.
- Provide human handoff and a way to disable AI features per tenant.
- Define retention and provider data-use settings before enabling production AI.

## 6. Infrastructure and SDLC

- Separate development, staging and production.
- Protect main branch and require review/status checks when team workflow is established.
- Run dependency, secret and static-analysis scans in CI.
- Pin dependencies and review security advisories.
- Apply least privilege to CI deployment tokens.
- Patch operating systems, runtimes and dependencies.
- Centralize logs and alert on auth anomalies, webhook failures, queue backlogs and unusual outbound volume.
- Test database backup restoration and incident recovery.

## 7. Operational controls

- Maintain an asset and data-flow inventory.
- Define severity levels and incident contacts.
- Maintain key rotation and access revocation runbooks.
- Monitor outbound message volume, failures, provider throttling and tenant-level anomalies.
- Keep an auditable record of administrative actions.
- Review permissions and connected providers periodically.

## 8. Compliance note

These requirements are a technical baseline, not a legal certification or determination that Kommify is compliant with any specific law. Before launch, obtain a jurisdiction- and use-case-specific review of India's DPDP Act/rules and any other applicable privacy, telecom, marketing and platform requirements.
