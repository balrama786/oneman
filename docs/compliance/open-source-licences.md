# Open-Source Licence and Compliance Review

**Status:** Preliminary review only; not legal advice or final clearance.  
**Review date:** 2026-12-18

## Candidate projects

### WACRM
Repository: https://github.com/ArnasDon/wacrm

Preliminary repository/package metadata reviewed in public research indicated MIT licensing. Confirm the exact LICENSE file and pinned commit before reuse. Inventory all production and development dependencies, UI assets, fonts, icons, templates and copied snippets; each may have separate terms.

### Chatwoot
Repository: https://github.com/chatwoot/chatwoot

The community code is described as MIT-licensed, while the `enterprise/` area has separate licensing terms. Do not copy enterprise code or assume every dependency/asset is MIT. Review exact files and current licence notices before adapting or redistributing.

### Evolution API
Repository: https://github.com/EvolutionAPI/evolution-api

Preliminary research identified Apache-2.0 terms with additional project-specific brand-protection and usage-notification conditions described by the project. Read the complete current LICENSE, NOTICE and trademark/branding terms at the exact commit. Do not remove notices or imply endorsement. Production Kommify messaging must use the official Meta Cloud API path, not unofficial WhatsApp Web automation.

### Pipecat
Repository: https://github.com/pipecat-ai/pipecat

Preliminary research identified BSD-2-Clause. Preserve required copyright and licence notices in distributions and review third-party dependencies and integrations independently.

## Required compliance process

1. Pin each candidate to an immutable commit SHA.
2. Save the full licence text and NOTICE files from that commit.
3. Generate a software bill of materials (SBOM).
4. Inventory direct and transitive dependencies and their licences.
5. Inspect copied source, assets, fonts, icons, logos and documentation.
6. Record modifications and source attribution.
7. Check patent, trademark, attribution, notice and redistribution obligations.
8. Identify copyleft or source-disclosure obligations before combining or distributing code.
9. Review hosted-service terms, API terms and platform policies separately from software licences.
10. Re-run the review when dependencies or reused source changes.

## Commercial distribution checklist

- [ ] Licence file retained where required.
- [ ] Copyright and attribution notices retained.
- [ ] NOTICE obligations fulfilled.
- [ ] Trademarks and project branding handled separately.
- [ ] Enterprise/commercial-only directories excluded unless separately licensed.
- [ ] Dependency licences reviewed and documented.
- [ ] SBOM generated and archived.
- [ ] Modified files tracked.
- [ ] No credentials, customer data or private keys included.
- [ ] Legal review completed for ambiguous or non-standard terms.

## Disclaimer

This document is a preliminary engineering compliance checklist, not a legal opinion. It does not establish that any candidate is cleared for Kommify commercial use. Final clearance requires exact-commit and dependency-level review by qualified counsel where needed.
