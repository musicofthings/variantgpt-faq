---
title: Validation Suite
layout: default
parent: VariantGPT FAQ
nav_order: 5
---

# Validation Suite

VariantGPT ships three complementary validation layers. Use the layer that matches the question you are asking.

| Layer | Where | Question it answers |
|---|---|---|
| **A. ClinVar audit** | Workbench panel (automatic) | On *this* case, how often do our tiers match ClinVar (≥2★)? |
| **B. Franklin diff** | `/cases/:id/diff` | On the *same* trio, where do we disagree with Franklin/Genoox? |
| **C. GIAB benchmark** | Engine script `tracks/giab_benchmark.py` | Reproducible per-tier P/R/F1 and Cohen’s κ on GIAB + ClinVar |

Detailed methodology and result tables for the product repo live in:

- [GIAB_benchmark.md](https://github.com/musicofthings/variantgpt-trios/blob/main/GIAB_benchmark.md)  
- [GenomeAsia_config.md](https://github.com/musicofthings/variantgpt-trios/blob/main/GenomeAsia_config.md)  
- [Benchmarks.md](https://github.com/musicofthings/variantgpt-trios/blob/main/Benchmarks.md)  

---

## A. ClinVar audit (per case)

When you open a case workbench, the ClinVar audit panel compares VariantGPT tiers to ClinVar classifications with sufficient review status (multi-submitter / expert panel / practice guideline — typically **≥2 stars**).

**Use it for:**

- Spot-checking production cases after engine changes  
- Finding missed P/LP or over-calls before sign-off  
- Snapshotting concordance into lab quality records  

Paste headline counts into your internal QA log whenever you care about a release boundary.

---

## B. Franklin (Genoox) cross-platform diff

Upload or drop a Franklin export (CSV) for the same case. Variants are joined by genomic key (`chr`, `pos`, `ref`, `alt`). Franklin sub-flavors of uncertain significance collapse to VUS for tier comparison.

**Buckets you will see:**

| Bucket | Meaning |
|---|---|
| Concordant | Same tier both platforms |
| BOTH_DIFFER | Same variant, different tier |
| FRANKLIN_ONLY | Present in Franklin export, not in VariantGPT candidate set |
| VARIANTGPT_ONLY | Present in VariantGPT, not in Franklin export |

### Interpreting South Asian disagreements

Franklin historically leans on GenomeAsia for some SA classification. Until your VariantGPT GenomeAsia track is active and aligned, expect bias in SA-common variants. Conversely, when **IndiGenomes BS1** fires in VariantGPT and Franklin lacks IndiGen, **VariantGPT LB vs Franklin VUS** can be an intended difference — not necessarily an ACMG bug.

Common patterns:

| Pattern | Likely cause |
|---|---|
| Franklin LP, VariantGPT VUS, no ClinVar | Missing functional / segregation criterion (e.g. PS3) |
| Franklin VUS, VariantGPT LB after reclass | SAS AF source fired BS1 |
| Franklin keeps, VariantGPT filters | Rare-AF cutoff (e.g. gnomAD > 1%) |

---

## C. GIAB / ClinVar truth-set benchmark

**Setup concept:** run the VariantGPT pipeline on the GIAB Ashkenazim trio (HG002 / HG003 / HG004), GRCh38, default settings; score detection against GIAB high-confidence truth; score classification concordance against a pinned ClinVar snapshot (≥2★).

**Headline metrics to track across releases:**

- Overall accuracy and **Cohen’s κ** on matched ClinVar variants  
- Per-tier precision / recall / F1 (P, LP, VUS, LB, B)  
- SNV recall vs GIAB truth in high-confidence regions  
- Confusion matrix (ours × ClinVar)  
- Optional **ROI table** for SAS sources (gnomAD-only vs +IndiGen vs +GenomeAsia) — most informative on South Asian cases, not Ashkenazi GIAB alone  

{: .note }
Keep benchmarks honest: one row per engine release/tag, same cases across versions, archive `benchmark.json`, and open issues on regressions instead of cherry-picking cases.

---

## Product success targets (from PRD)

These are design targets for the platform, not guarantees for every case:

- Concordance with ClinVar ≥2★ on benchmark sets aiming at **≥90%** for P/LP/B/LB (VUS measured separately)  
- On Indian cohorts, demonstrate **net VUS reduction** with criterion-level rationale per move  
- Trio WES-scale engine runtime targets under lab hardware budgets; interactive edge actions stay snappy  

Always re-validate after ACMG criterion changes, AF threshold rebalances, or new population tracks.

---

## Related

- [South Asian reclassification]({% link docs/reclassification.md %})  
- [Clinical governance]({% link docs/governance.md %})  
- Product benchmarks file: [Benchmarks.md](https://github.com/musicofthings/variantgpt-trios/blob/main/Benchmarks.md)  
