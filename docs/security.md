---
title: Security & Privacy
layout: default
parent: VariantGPT FAQ
nav_order: 7
---

# Security & Privacy

This page summarizes how VariantGPT is designed to handle authentication, tenancy, and sensitive genomic/clinical data. It is **not** legal advice. For the full product security write-up see [security.md in the application repo](https://github.com/musicofthings/variantgpt-trios/blob/main/security.md).

---

## Threat model (high level)

VariantGPT processes **genetic sequences and clinical context** that can be treated as PHI / special-category data depending on jurisdiction. Main risk themes:

- Unauthorized access to another user’s cases  
- Leakage of VCFs or reports via misconfigured storage or long-lived URLs  
- Over-sharing genomic identifiers into LLM prompts or logs  
- Incomplete deletion after patient withdrawal  

---

## Authentication & tenancy

| Control | Behavior |
|---|---|
| **Clerk JWT** | SPA attaches `Authorization: Bearer` on API calls; Worker validates against Clerk JWKS |
| **Owner-scoped cases** | Each case stores `owner_id`; non-owners receive **404** on case routes |
| **Public paths** | Health checks and HMAC-signed internal webhooks only |
| **Dev mode** | If Clerk is unset, single-tenant synthetic user for local development — not for production PHI |
| **CORS** | Allowlist of origins (`ALLOWED_ORIGINS`); never `*` in production |

---

## Data layout

| Store | Contents |
|---|---|
| **R2 (object storage)** | Raw VCFs, `case.json`, reports, engine stage caches |
| **D1 (SQL)** | Case metadata, members, jobs, candidate variants, decisions, audit log — not full WGS tables |
| **Fly engine** | Ephemeral processing; pulls from R2, writes results back; designed to **scale to zero** when idle |

Uploads use **presigned** short-lived URLs. Mutating API routes require auth.

---

## LLM / AI boundaries

- AI is used for **drafting** (synopsis, optional HPO extraction), not for final classification  
- Prompts should carry **ledger fields**, not entire VCFs  
- Prefer AI Gateway logging of hashes/token counts over raw clinical free text in long-term logs  
- On failure, UI degrades to deterministic results only  

---

## HIPAA / GDPR themes (organizational duties)

Technical controls above **support** responsible research workflows; they do **not** alone satisfy HIPAA, GDPR, or lab accreditation.

Before real patient data in production environments, organizations typically must:

1. Define controller vs processor roles  
2. Execute **BAAs / DPAs** with subprocessors (e.g. Cloudflare, Fly.io, Clerk, LLM vendors)  
3. Complete a **DPIA** where required for systematic genetic/health processing  
4. Enforce MFA and least-privilege curator accounts  
5. Define retention and a verified **delete case** path (R2 + D1 + caches)  
6. Map cross-border transfers and use SCCs/region pinning where required  

{: .warning }
**Without appropriate contracts and governance, do not upload identifiable patient VCFs to a multi-tenant hosted stack.**

Genomic data is resistant to classic de-identification; assume re-identification risk unless expert determination says otherwise.

---

## Operator checklist (summary)

- Secrets only in platform secret managers — never commit `.env` with production keys  
- Restrict who can access Fly credentials and R2  
- Rotate keys after personnel changes  
- Alert on anomalous download volume and auth failures  
- Train staff not to paste patient data into public chat tools  
- Use only demo fixtures (e.g. `data/test/demo_trio`) in CI and screenshots  

---

## Incident response (baseline)

If PHI may have left the trusted boundary:

1. **Contain** — revoke URLs, rotate keys, disable affected cases  
2. **Assess** — scope cases, fields, subprocessors; preserve audit logs carefully  
3. **Notify** — legal/privacy officer; regulatory clocks may apply (e.g. GDPR 72h, HIPAA timelines)  
4. **Remediate** — purge copies, fix misconfiguration, document root cause  
5. **Review** — update runbooks and this FAQ if user-facing behavior changes  

Report active exposure via a **private** security advisory to maintainers, not a public issue.

---

## Related

- [Clinical governance]({% link docs/governance.md %})  
- [Limitations]({% link docs/limitations.md %})  
- [Data inputs]({% link docs/data-inputs.md %})  
