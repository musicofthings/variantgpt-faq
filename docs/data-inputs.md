---
title: Data Inputs
layout: default
parent: VariantGPT FAQ
nav_order: 2
---

# Data Inputs

## Supported genomic inputs

VariantGPT is a **germline** interpretation platform. Primary input is **VCF** (plain or bgzipped; tabix optional for external tracks).

| Input | Support in v1 |
|---|---|
| Germline SNVs + small indels | **Yes** — core product |
| Reference builds | **GRCh37 / hg19** and **GRCh38 / hg38** (auto-detect; canonicalize toward GRCh38 with liftover where configured) |
| Pedigree shapes | Singleton, duo, trio (and generalized pedigrees in the engine model) |
| Somatic / tumor-only VCF | **No** — not a v1 use case |
| BAM / CRAM primary analysis | **No** — input is post-calling VCF |
| CNV / SV as primary input | Stretch / secondary; not the main FAQ workflow |

The platform expects **high-quality clinical or research germline VCFs** from an accredited or well-characterized calling pipeline. VariantGPT does not re-align reads or re-call variants from scratch.

---

## Per-member VCF upload

- Upload **one VCF per pedigree member** who has a sample  
- In-browser **header sniff** reads sample name and helps infer build  
- If VCF sample names do not match pedigree roles, use the mapping control before run  
- Large WGS VCFs are stored in object storage (R2); the engine pulls them off-edge  

{: .note }
Sites where the **proband is not a carrier** are dropped early to reduce the candidate set. Common variants (e.g. gnomAD AF ≥ 1% under default rare filter) are also filtered before full annotation.

---

## Reference build handling

1. Auto-detect from VCF header (`##contig` lengths / `##reference`)  
2. If ambiguous, infer from coordinate checks or prompt the user  
3. Normalize chromosome naming and multi-allelic sites (split, left-align, trim)  
4. Variants that fail liftover (when applicable) should be **flagged**, not silently dropped  

Always confirm the genome build matches your laboratory’s calling pipeline.

---

## Pedigree

Pedigree is required for meaningful inheritance modeling.

| Field | Purpose |
|---|---|
| Relationship / role | Proband, mother, father, siblings, etc. |
| Sex | Sex check and X/Y-linked models |
| Affected status | Affected / unaffected / unknown — drives AD inherited, PP1, BS4-style logic |
| Consanguinity | Clinical context + AR expectations |
| Missing sample | Duo or incomplete families still run; some criteria weaken or do not fire |

**QC the engine may run (family joint analysis):** call-rate / depth summaries, Mendelian error rate (sample-swap signal), sex check, relatedness sanity, contamination heuristics from allele balance.

---

## Phenotype (HPO)

Phenotype is **required**: at least one **Human Phenotype Ontology (HPO)** term to proceed.

- Enter terms via typeahead (term + ID chips)  
- Optional: free-text clinical history can yield **LLM-suggested** HPO candidates (dashed chips) that a curator **confirms** before they join the case set  
- Engine matches variant genes against case HPO terms (HPO consortium gene–phenotype mappings) and boosts priority when genes overlap  

### With vs without phenotype

| Without phenotype | With phenotype |
|---|---|
| Thousands of rare candidates stay hard to triage | Gene–phenotype overlap elevates relevant candidates |
| Incidental rare variants compete equally | “Phenotype match only” filter focuses the workbench |
| PP4-style phenotype criteria rarely justified | Specific presentations can support phenotype-relevance evidence |

---

## Clinical history

Capture structured and free-text context used in intake, report, and (optionally) AI drafting:

- Age of onset  
- Consanguinity notes  
- Family history narrative  
- Prior testing  
- Free-text clinical narrative  

This text appears on the report’s patient/clinical sections. Do not put credentials or unnecessary identifiers in free text.

---

## Annotation sources (what the engine pulls)

For each candidate variant the pipeline gathers (availability depends on network/track configuration):

| Layer | Examples |
|---|---|
| Molecular | Gene, MANE transcript, HGVS c./p., consequence, exon (VEP REST) |
| Clinical assertions | ClinVar significance, review stars, conditions, variation ID |
| Population AF | gnomAD v4 (incl. ancestry strata), **IndiGenomes**, GenomeAsia, GenomeIndia (when track present) |
| Predictors | AlphaMissense, REVEL, CADD, SpliceAI, SIFT, PolyPhen2, MutationTaster, LRT, FATHMM, PROVEAN, MetaSVM/LR, VEST4, phyloP, GERP (dbNSFP panel) |
| Gene context | NCBI/mygene summaries, OMIM |
| Phenotype | HPO gene matches for case terms |

---

## Data quality considerations

VariantGPT assumes:

- Correct genome build selection and consistent contig naming  
- High-quality variant calling (FILTER, depth, GQ, allele balance)  
- Honest pedigree structure (mis-assigned parents break de novo / comp-het logic)  
- Phenotype terms that reflect the **proband’s** presentation  

**Engine GT-level QC defaults (illustrative):** low GQ / depth and extreme allele balance may drop or downgrade calls; de-novo confidence is graded (HIGH → PS2 territory, MEDIUM → PM6, LOW → not fired). Exact thresholds are engine-configurable and versioned.

Poor input quality reduces reliability of inheritance models and ACMG criteria that depend on parental absence or depth.

---

## Related

- [Getting started]({% link docs/getting-started.md %})  
- [Variant interpretation]({% link docs/interpretation.md %})  
- [Security & privacy]({% link docs/security.md %}) — how VCF/PHI are stored and who can access cases  
