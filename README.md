# Kommify

Kommify is being developed as a multi-tenant WhatsApp CRM and AI communication SaaS.

## Product direction

- Hybrid open-source reuse, with WACRM as the primary starter candidate.
- Next.js + Supabase/PostgreSQL foundation, retaining Supabase Auth and RLS where validated.
- Official Meta WhatsApp Cloud API for production.
- Multiple workspaces per user and multiple WhatsApp numbers per tenant.
- Per-number access can be shared with eligible tenant members or restricted to selected teams/members.
- CRM/Customer 360, shared inbox, AI assistance, automation, campaigns, billing and later voice AI.

## Documentation

### Phase 0 — Discovery and audit
- [System architecture](docs/architecture/system-architecture.md)
- [Technology decisions](docs/architecture/technology-decisions.md)
- [Open-source reuse matrix](docs/architecture/open-source-reuse-matrix.md)
- [Tenant security](docs/security/tenant-security.md)
- [Security requirements](docs/security/security-requirements.md)
- [Implementation roadmap](docs/implementation/roadmap.md)
- [Initial GitHub issue backlog](docs/implementation/github-issues.md)
- [Open-source licence review](docs/compliance/open-source-licences.md)

### Phase 1 — SaaS foundation
- [Foundation specification](docs/phase-1/phase-1-foundation-spec.md)
- [Proposed database model](docs/phase-1/database-model.md)
- [Authorization model](docs/phase-1/authorization-model.md)
- [Migration and acceptance plan](docs/phase-1/migration-and-acceptance-plan.md)

## Implementation status

Phase 0 documentation and preliminary WACRM source review are complete. Phase 1 technical specification is documented. Application code, database migrations and production infrastructure have not yet been changed.

## Engineering rules

- Tenant isolation is a database-enforced security boundary.
- Never trust tenant IDs or roles supplied by the client.
- Keep provider secrets server-side.
- Use official Meta Cloud API for production WhatsApp messaging.
- Prefer additive, reviewed schema migrations.
- Require tests and security review before production deployment.
