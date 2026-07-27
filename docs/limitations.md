---
title: Limitations & Disclaimer
layout: default
parent: VariantGPT FAQ
nav_order: 8
---

# Limitations & Disclaimer

## Research-use / non-diagnostic

{: .warning }
**VariantGPT is intended for research use and clinical decision support only.** It does **not** provide medical diagnoses, treatment recommendations, or certified clinical laboratory results. Every signed report must carry the research-use disclaimer. All outputs require review by qualified professionals under local regulations and institutional policies.

Reclassification proposals **never auto-commit**. A human curator decision is recorded for every reportable tier change.

---

## Known limitations

VariantGPT outputs are limited by:

| Area | Limitation |
|---|---|
| **Input quality** | Calling errors, sample swaps, low depth, and wrong build propagate into inheritance and ACMG |
| **Annotation completeness** | Live APIs and local tracks can be incomplete, delayed, or unavailable |
| **Population representation** | Even IndiGenomes / GenomeAsia / GenomeIndia do not cover all Indian / South Asian diversity |
| **Phenotype specificity** | Sparse or non-specific HPO terms weaken prioritization and PP4-style evidence |
| **Functional evidence** | PS3 / deep functional literature integration may be incomplete or curator-entered |
| **Ultra-rare / novel variants** | May lack ClinVar, predictors, or AF support — remain uncertain for good reason |
| **Pedigree incompleteness** | Singleton/duo cannot confirm de novo or fully phase comp-het |
| **AI drafts** | Can be fluent yet incomplete; they must not override the ledger |

---

## What VariantGPT does **not** do

- Make diagnoses or prescribe treatment  
- Replace Sanger / orthogonal laboratory validation where required  
- Replace clinician or laboratory director judgment  
- Primary read alignment or variant calling from BAM/CRAM as the main product path  
- Full somatic / oncology interpretation workflows (explicit non-goal for v1)  
- Guarantee concordance with any single commercial platform (Franklin, VarSome, etc.)  
- Satisfy HIPAA, GDPR, CLIA, CAP, or IVD requirements by installation alone  
- Auto-upgrade frequency signals into Pathogenic without human review  

---

## Scope boundaries (v1 product)

**In scope:** germline SNVs and small indels; singleton/duo/trio (and generalized pedigree models); ACMG point classification; South Asian VUS reclassification; HPO prioritization; bounded LLM assist; PDF/JSON/TSV report; audit log and e-sign patterns.

**Out of scope / later:** CNV/SV as primary product, mitochondrial heteroplasmy modeling, pharmacogenomics star-alleles, repeat expansions, issuing clinical diagnoses.

---

## Responsible use checklist

1. Confirm genome build and sample identity before trusting de novo calls  
2. Review the **evidence ledger**, not only the tier chip  
3. Inspect **South Asian AF** whenever a VUS is borderline or reclassified  
4. Treat AI synopsis as editable draft text  
5. Document accept/reject decisions on proposals  
6. Keep demo data in public screenshots — never real patient identifiers  
7. Complete local validation before any clinical deployment  

---

## Related documents (application repository)

- [VariantGPT_PRD_TRD.md](https://github.com/musicofthings/variantgpt-trios/blob/main/VariantGPT_PRD_TRD.md)  
- [security.md](https://github.com/musicofthings/variantgpt-trios/blob/main/security.md)  
- [Benchmarks.md](https://github.com/musicofthings/variantgpt-trios/blob/main/Benchmarks.md)  
- [README.md](https://github.com/musicofthings/variantgpt-trios/blob/main/README.md)  

---

## Disclaimer (short form)

VariantGPT reports are **research-use, human-signed** outputs with an explicit **non-diagnostic** disclaimer. Security, privacy, and validation controls support responsible research workflows; they do not by themselves authorize diagnostic use. For diagnostic deployment, plan a separate clinical validation track with formal risk management and jurisdiction-specific regulatory requirements.
