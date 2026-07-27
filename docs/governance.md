---
title: Clinical Governance
layout: default
parent: VariantGPT FAQ
nav_order: 6
---

# Clinical Governance & Compliance

## Decision-support positioning

VariantGPT is a **clinical decision-support / research interpretation** system, not an autonomous diagnostic device.

| Principle | Implementation |
|---|---|
| Human-in-the-loop | Curator must accept/reject/modify every reclassification proposal |
| No silent promotion | Reportable tier changes write `decisions` + `audit_log` |
| Expert sign-off | Reports carry signatory block and research-use disclaimer |
| Deterministic spine | ACMG engine owns classification; LLM only drafts |

---

## What “governance-ready” means in the product

### Traceability

For each case you can reconstruct:

- Who created the case (owner)  
- Which VCFs and pedigree were used  
- Engine version / cache stage versions where recorded  
- Which ACMG criteria fired and why (evidence ledger)  
- Which reclass proposals were accepted, rejected, or modified — by whom, when, with notes  
- Which variants were selected for the signed report  

### Reproducibility

- Stage caches and versioned annotation stages support resume and re-run discipline  
- AI calls (when used) should log model identity / prompt hash / token counts rather than treating chat as authority  
- Benchmarks and ClinVar snapshots should be pinned when publishing concordance claims  

### Separation of concerns

| Component | Responsibility |
|---|---|
| Python engine | Genotypes → candidates → ACMG + reclass proposals |
| Edge API | Auth, tenancy, orchestration, decisions API |
| SPA | Review UX, selection, print report |
| Human curator | Clinical meaning, final tier, signature |

---

## Regulatory posture

{: .warning }
VariantGPT **does not** by itself confer regulatory approval, CLIA/CAP accreditation, or CE/IVD status. Deploying in a clinical environment requires local validation, SOPs, and institutional governance approval.

Before processing real patient data in a regulated context, organizations typically need:

- Local clinical validation against known positives/negatives  
- SOP alignment (intake, review, escalation, sign-out)  
- Privacy/legal review (see [Security & privacy]({% link docs/security.md %}))  
- Subprocessor agreements (BAAs / DPAs) where applicable  
- Training for curators on tool limitations  

---

## Audit & MDT use

VariantGPT supports multidisciplinary discussion by:

- Presenting **explicit evidence** rather than a single opaque score  
- Showing **family genotypes** next to inheritance claims  
- Surfacing **population AF across ancestries**, not only global AF  
- Logging **human decisions** on automated proposals  

Export formats (PDF / JSON / TSV) support archival in laboratory information systems according to your local policy.

---

## Recommended operating rules

1. Never auto-release a report without a named signatory  
2. Require dual review for first-time pathogenic calls in critical genes (local SOP)  
3. Treat AI synopsis as **draft text only**  
4. Re-run ClinVar audit after major engine upgrades  
5. Document accepted reclassifications that disagree with external platforms  
6. Purge cases on patient withdrawal per retention policy  

---

## Related

- [Limitations & disclaimer]({% link docs/limitations.md %})  
- [Security & privacy]({% link docs/security.md %})  
- Product security doc: [security.md](https://github.com/musicofthings/variantgpt-trios/blob/main/security.md)  
