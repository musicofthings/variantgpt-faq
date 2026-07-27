---
title: South Asian Reclassification
layout: default
parent: VariantGPT FAQ
nav_order: 4
---

# South Asian Reclassification

## Why this exists

ACMG/AMP frequency criteria (**BA1**, **BS1**, **PM2**) are commonly calibrated on datasets that under-represent Indian and other South Asian diversity. In practice that means:

- A variant that is **common in an Indian endogamous group** may look rare or absent in gnomAD-global → unjustified **PM2**  
- A **benign founder** allele may remain forever **VUS**  
- Laboratories serving South Asian patients carry an inflated VUS burden and longer review times  

VariantGPT’s reclassification engine re-evaluates frequency evidence using **South Asian–relevant sources**, then emits a **proposal** — never a silent tier change.

---

## When it runs

1. Baseline ACMG point classification completes  
2. Engine considers variants called **VUS** (and optionally conflicting ClinVar VUS, depending on configuration)  
3. Allele frequencies are taken from configured SAS sources  
4. Frequency criteria are recomputed; point sum may cross a tier boundary  
5. If the tier would change, a **`reclass_proposal`** is stored with changed criteria, AF evidence, and point delta  

{: .important }
**Frequency alone never auto-upgrades to Pathogenic.** Founder-pathogenic patterns are flags for human review, not automated P calls.

---

## Population sources

| Source | Role |
|---|---|
| **IndiGenomes** | Indian cohort AF; live API enrichment in production path (proxied when needed) |
| **GenomeAsia 100K** | South/SE Asian pilot AF track |
| **GenomeIndia** | Optional drop-in track when an approved AF extract is available |
| **gnomAD** | Global + ancestry strata used in baseline annotation |
| **gnomAD-SAS** | Available in multi-ancestry annotation; **not** treated as a sufficient stand-in for Indian population structure in the dedicated SAS reclass set |

Default SAS source set concept: `indigenomes`, `genomeasia`, `genomeindia` (as configured). Highest informative AF among active SAS sources drives BS1 / PM2 retraction logic.

---

## What a proposal looks like

In the workbench, reclassified rows carry a distinct visual treatment (e.g. sienna highlight and delta badge such as `VUS → LB`).

Each proposal includes:

- **From tier → to tier** and point delta  
- **Changed criteria** (e.g. PM2 retracted, BS1 fired)  
- **Per-source AF evidence**  
- **Snapshot / version context** for audit  

### Curator decisions

| Action | Effect |
|---|---|
| **Accept** | Commit proposed tier for reporting; write decision + audit log |
| **Reject** | Keep baseline tier; log rejection |
| **Modify** | Curator sets alternate outcome / note; log modification |

No proposal becomes reportable without a human decision trail.

---

## Worked example (conceptual)

| Field | Value |
|---|---|
| Gene / consequence | Missense in a recessive disease gene |
| gnomAD global AF | Extremely low → baseline **PM2** fires |
| IndiGenomes AF | Above BS1 threshold for this context |
| Baseline tier | VUS |
| Proposal | VUS → **Likely Benign** (PM2 off, BS1 on) |
| Required next step | Curator reviews gene mechanism, clin context, and accepts/rejects |

If Franklin (or another platform) lacks IndiGenomes, you may see systematic **VariantGPT more benign** disagreements on South Asian–common alleles. That can be expected product behavior — validate with [Franklin diff]({% link docs/validation.md %}) and ClinVar where stars are high.

---

## Safety rails

- Runs primarily on **VUS** (bounded scope)  
- **Human gate** on every reportable change  
- Append-only **decisions** and **audit_log**  
- Research-use disclaimer on every signed report  
- Recompute can be driven by live AF re-query when thresholds or tracks change (edge API)  

---

## Related

- [Variant interpretation]({% link docs/interpretation.md %})  
- [Validation suite]({% link docs/validation.md %})  
- [Limitations]({% link docs/limitations.md %})  
