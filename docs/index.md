---
title: VariantGPT FAQ
layout: default
nav_order: 2
has_children: true
permalink: /docs/
---

# VariantGPT FAQ

End-user questions about **VariantGPT** — a South Asian–aware platform for germline variant interpretation on **singleton**, **duo**, and **trio** pedigrees.

## Quick answers

**What is VariantGPT?**  
An ACMG/AMP classification workbench with a transparent evidence ledger, pedigree-aware inheritance modeling, HPO-driven prioritization, optional AI-drafted synopses, and a dedicated **South Asian VUS reclassification** step against Indian-cohort allele frequencies.

**Is it diagnostic?**  
No. Outputs are **research-use only**, human-signed, and non-diagnostic. See [Limitations]({% link docs/limitations.md %}).

**Does AI decide pathogenicity?**  
No. Classification is deterministic (Tavtigian point system). The LLM only drafts narratives and may suggest HPO terms for curator confirmation. Reclassification proposals never auto-commit.

**What inputs do I need?**  
Member VCFs (germline SNVs/indels), a pedigree, at least one HPO term, and clinical history. Details in [Data inputs]({% link docs/data-inputs.md %}).

**How do I validate results?**  
Use the built-in [validation suite]({% link docs/validation.md %}): per-case ClinVar audit, Franklin CSV diff, and GIAB/ClinVar benchmark tooling.

---

## Browse by topic

1. [Getting started]({% link docs/getting-started.md %}) — product overview, pipelines, end-to-end workflow  
2. [Data inputs]({% link docs/data-inputs.md %}) — VCFs, builds, pedigree, phenotype, quality  
3. [Variant interpretation]({% link docs/interpretation.md %}) — ACMG criteria, inheritance, predictors, AI synopsis  
4. [South Asian reclassification]({% link docs/reclassification.md %}) — why it exists and how proposals work  
5. [Validation suite]({% link docs/validation.md %}) — ClinVar, Franklin, GIAB  
6. [Clinical governance]({% link docs/governance.md %}) — human-in-the-loop, audit, sign-off  
7. [Security & privacy]({% link docs/security.md %}) — auth, tenancy, PHI handling themes  
8. [Limitations & disclaimer]({% link docs/limitations.md %}) — scope boundaries and non-diagnostic use  

Product source and technical specs live in the application repository:  
[github.com/musicofthings/variantgpt-trios](https://github.com/musicofthings/variantgpt-trios)
