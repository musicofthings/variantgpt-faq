---
title: Home
layout: home
nav_order: 1
description: "VariantGPT FAQ — South Asian–aware clinical variant interpretation"
permalink: /
---

# VariantGPT
{: .fs-9 }

South Asian–aware clinical variant interpretation for **trio**, **duo**, and **singleton** germline cases.
{: .fs-6 .fw-300 }

[Browse the FAQ]({% link docs/index.md %}){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[Getting started]({% link docs/getting-started.md %}){: .btn .fs-5 .mb-4 .mb-md-0 }

---

## What it does

VariantGPT runs **ACMG/AMP** classification with a full evidence ledger, then re-scores VUS against **Indian-cohort allele frequencies** (IndiGenomes, GenomeAsia, GenomeIndia) so variants common in South Asian populations are not stuck as “rare” by European-weighted baselines.

| Capability | What you get |
|---|---|
| **Pipelines** | Singleton, duo, or trio — same engine, pedigree shape drives inheritance calls |
| **Classification** | Tavtigian point-based ACMG/AMP with fired criteria, strengths, and sources |
| **South Asian reclassification** | Population-AF recalibration → *proposal only*; human accept / reject / modify |
| **Phenotype** | HPO typeahead + gene–phenotype matching to prioritize candidates |
| **AI assist** | Optional per-variant clinical synopsis (drafting only — never auto-classifies) |
| **Report** | Print-ready clinical report with methods, limitations, and research-use disclaimer |
| **Validation** | Three-layer suite: ClinVar audit, Franklin cross-diff, GIAB benchmark |

---

## Who it is for

- **Clinical geneticists / molecular pathologists** — review a family case, adjudicate VUS, sign and export a report  
- **Bioinformaticians** — run the engine, manage AF tracks, check concordance  
- **Genetic counsellors** — read inheritance, carrier, and recurrence implications  
- **Researchers** — cohort reclassification studies and evidence audit  

---

## Typical journey

1. **Choose a pipeline** — singleton, duo, or trio  
2. **Intake** — pedigree, HPO terms, clinical history, VCF upload per member  
3. **Run analysis** — preprocess → joint merge & QC → annotate → ACMG → South Asian reclass → HPO match  
4. **Workbench** — filter by inheritance and tier; open the evidence ledger and population-AF panel  
5. **Adjudicate** — accept, reject, or modify each reclassification proposal (logged)  
6. **Report** — select findings, generate print-grade PDF/JSON/TSV, human sign-off  

---

## Why South Asian–aware?

ACMG frequency criteria (BA1, BS1, PM2) are largely calibrated on European-weighted data. For Indian and other South Asian probands that systematically misfires:

- Variants **common in Indian endogamous groups** look rare/absent in gnomAD-global and wrongly accrue **PM2**  
- Truly benign founder variants stay stuck as **VUS**  

VariantGPT re-evaluates frequency criteria against **IndiGenomes**, **GenomeAsia**, and **GenomeIndia** (when available). gnomAD-SAS alone is not treated as representative of Indian population structure. Reclassifications never auto-commit.

[How reclassification works →]({% link docs/reclassification.md %})

---

## Architecture at a glance

```
Cloudflare Pages (SPA)  →  Worker API (Clerk-auth, owner-scoped cases)
                              ├── D1  cases, jobs, decisions, audit
                              ├── R2  VCFs, case.json, reports, caches
                              └── Fly.io engine  Python ACMG + reclass pipeline
```

The interactive app stays on the edge; heavy VCF genomics run off-edge and scale to zero between jobs.

[Product repository →](https://github.com/musicofthings/variantgpt-trios)

---

## Research use only

{: .warning }
**Non-diagnostic.** Every signed report carries a research-use disclaimer. VariantGPT does not make diagnoses, replace laboratory validation, or replace clinician judgment. Human curator review is required for every reportable tier change.

[Limitations & disclaimer →]({% link docs/limitations.md %})
· [Governance →]({% link docs/governance.md %})
· [Security & privacy →]({% link docs/security.md %})

---

## FAQ topics

| Topic | Start here |
|---|---|
| Product overview & first case | [Getting started]({% link docs/getting-started.md %}) |
| VCFs, pedigree, HPO, history | [Data inputs]({% link docs/data-inputs.md %}) |
| ACMG, inheritance, AI synopsis | [Variant interpretation]({% link docs/interpretation.md %}) |
| IndiGenomes / GenomeAsia / proposals | [South Asian reclassification]({% link docs/reclassification.md %}) |
| ClinVar, Franklin, GIAB | [Validation suite]({% link docs/validation.md %}) |
| Human-in-the-loop & audit | [Clinical governance]({% link docs/governance.md %}) |
| Auth, PHI, HIPAA/GDPR themes | [Security & privacy]({% link docs/security.md %}) |
| What it does *not* claim | [Limitations & disclaimer]({% link docs/limitations.md %}) |
