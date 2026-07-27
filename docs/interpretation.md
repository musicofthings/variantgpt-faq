---
title: Variant Interpretation
layout: default
parent: VariantGPT FAQ
nav_order: 3
---

# Variant Interpretation

## Philosophy

VariantGPT combines **deterministic ACMG/AMP point classification** with a transparent **evidence ledger**. It does **not** treat the LLM as a classifier.

| Layer | Role |
|---|---|
| **ACMG point engine** | Owns baseline tier (Pathogenic → Benign) |
| **South Asian reclass** | Proposes tier moves on VUS from population-AF recalibration |
| **HPO matching** | Prioritizes and can support phenotype-relevance criteria |
| **AI synopsis** | Drafts readable narrative from structured fields only |
| **Human curator** | Accepts/rejects proposals, selects report findings, signs |

---

## ACMG/AMP point system

Classification follows the **ClinGen SVI / Tavtigian Bayesian point system** (thresholds config-driven):

| Point sum (typical defaults) | Tier |
|---|---|
| ≥ +10 | Pathogenic (P) |
| +6 … +9 | Likely Pathogenic (LP) |
| 0 … +5 (no benign dominance) | VUS |
| −1 … −6 | Likely Benign (LB) |
| ≤ −7 | Benign (B) |

Strength contributions (pathogenic supporting/moderate/strong/very strong; benign supporting/strong; stand-alone benign handled separately) map to signed points. Gene- or VCEP-specific strength overrides are supported in the design.

### Criteria the engine evaluates (illustrative)

| Criterion | Typical automation | Notes |
|---|---|---|
| **PVS1** | Auto* | LoF in genes where LoF is mechanism; ClinGen PVS1 tree strength modulation |
| **PS1 / PM5** | Auto | Same AA / same residue pathogenic precedent |
| **PS2 / PM6** | Auto (pedigree) | Confirmed vs assumed de novo; confidence gated by parental QC |
| **PM1 / PM2 / PM4** | Auto | Hotspot/domain; rare/absent AF; in-frame length change |
| **PM3** | Auto (pedigree) | Comp-het in trans with pathogenic partner |
| **PP1 / BS4** | Auto (pedigree) | Co-segregation where relatives support it |
| **PP3 / BP4 / BP7** | Auto | Calibrated in-silico / synonymous-splice rules |
| **PP4** | Auto* | Phenotype relevance (e.g. HPO / Phrank-style coverage) |
| **BA1 / BS1 / BS2** | Auto | Frequency & healthy-adult observations — **re-checked on South Asian sources** |
| **PS3 / BS3 / PS4** | Stub / curated | Functional studies / case-control often need curator or future datasets |

\* Auto-proposed; curator may override strength or applicability. Deprecated PP5/BP6 are not used.

Every criterion writes a ledger row: **fired / not fired**, strength, triggering data point, and source.

---

## Evidence ledger

The workbench drawer is the transparency centerpiece:

- Fired criteria shown with strength tokens (e.g. `PM2 Supporting`)  
- Not-fired criteria remain visible but muted (auditability)  
- Grouped pathogenic vs benign  
- Population-AF panel compares gnomAD-global, ancestry strata, IndiGenomes, GenomeAsia, GenomeIndia  
- Predictor gauges (AlphaMissense, REVEL, CADD, SpliceAI, and broader dbNSFP panel)  

This ledger is what goes into the report’s fired-evidence section (print view drops not-fired rows for readability).

---

## Inheritance models

Per-variant inheritance assignment is pedigree-aware:

| Model | Meaning |
|---|---|
| `de_novo` | In proband; absent in available parents (confidence graded) |
| `ar_hom` | Autosomal recessive homozygous pattern |
| `comp_het` | Two hets in same gene; parental origin used for trans when possible |
| `ad_inherited` | Het transmitted from affected parent |
| `het_inherited` | Het from unaffected parent (common rare-het bucket) |
| `x_linked_*` / `y_linked` / `mitochondrial` | Sex-chr / MT flags |
| `unresolved` | No clean model |

Workbench tabs filter the candidate table by these models. **Reclassified** is a distinct tab for South Asian proposal rows.

---

## Prioritization

Priority score combines (among other signals):

- ACMG tier / points  
- Inheritance interest (e.g. de novo, recessive)  
- HPO gene match  
- Clinical assertion strength (ClinVar stars)  

Default sort is by priority. Use **Phenotype match only** to hide genes with no overlap to case HPO terms.

---

## AI synopsis

Per-variant clinical narrative can be drafted **on demand** (e.g. Claude via Cloudflare AI Gateway when configured):

- Prompt is structured: variant identity, fired ACMG, predictors, case context, HPO overlap  
- Designed so the model does **not** invent AFs or criteria outside the ledger  
- Cached client-side per `(caseId, variantId)` so reopening is free  
- Labeled as AI-drafted — review before any clinical use  
- Failure of AI does **not** block the deterministic classification UI  

---

## Example: germline missense in a gene of interest

**Inputs.** Rare missense in a gene with ClinVar pathogenicity for related conditions; strong phenotype match; absent from gnomAD-global but moderate AF in IndiGenomes.

**What VariantGPT shows**

1. Baseline ACMG points (e.g. PM2 + PP3 + PP4 considerations)  
2. ClinVar stars/conditions if present  
3. Family genotypes and inheritance model  
4. If baseline is VUS: **reclassification proposal** if South Asian AF fires BS1 / retracts PM2  
5. Optional AI synopsis summarizing only those fields  

**Clinician action.** Confirm pedigree QC, open primary literature/ClinVar submissions as needed, accept or reject the proposal, decide report inclusion.

---

## Explainability checklist

For every prioritized variant you should be able to answer:

1. Which inheritance model(s) apply, and at what confidence?  
2. Which ACMG criteria fired, at what strength, on what data?  
3. What do population AFs look like **globally vs South Asian sources**?  
4. Does the gene match case HPO terms?  
5. If reclassified — what delta, and who decided?  

If any answer is unclear, do not promote the finding to a signed report without further review.

---

## Related

- [South Asian reclassification]({% link docs/reclassification.md %})  
- [Validation suite]({% link docs/validation.md %})  
- [Clinical governance]({% link docs/governance.md %})  
