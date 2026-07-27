---
title: Getting Started
layout: default
parent: VariantGPT FAQ
nav_order: 1
---

# Getting Started

## What is VariantGPT?

VariantGPT is a **South Asian–aware clinical variant interpretation platform** for germline cases. It is built for geneticists who need Franklin-class trio/family interpretation — joint genotype reasoning, inheritance modeling, multi-database annotation, ACMG/AMP point classification, and a ranked, reportable output — with three differentiators:

1. **Transparency** — a full per-variant **evidence ledger** (every criterion considered, fired or not, with strength and source)  
2. **South Asian reclassification** — VUS re-scored against **IndiGenomes**, **GenomeAsia**, and **GenomeIndia** allele frequencies  
3. **Human-in-the-loop** — reclassification proposals and report sign-off never auto-commit  

{: .important }
VariantGPT does **not** make diagnoses or treatment decisions. It is a decision-support / research tool: expert review and confirmatory testing remain the clinical standard.

---

## Pipeline modes

The home screen offers three modes. All share the same engine; only pedigree shape changes what inheritance criteria can fire.

| Mode | VCFs | What you can call |
|---|---|---|
| **Singleton** | Proband only | Comp-het / AR-hom still surface where genotype supports them; **de novo cannot be confirmed** |
| **Duo** | Proband + one parent | De novo only at sites where the present parent is 0/0; trans-phasing partial |
| **Trio** | Proband + both parents | Full segregation; **PS2** (de novo strong) and trans-phased **comp-het** available |

{: .note }
**Trio is recommended** when both parental samples exist. Duo and singleton remain fully supported for incomplete pedigrees.

---

## End-to-end workflow

### 1. Home → choose pipeline
Open the app and pick **Singleton**, **Duo**, or **Trio**. You can also browse existing cases or tracks from the home tiles.

### 2. Intake (`/cases/new`)
Complete the guided intake sections:

| Section | Required | Notes |
|---|---|---|
| **Pedigree** | Yes | Seeded from pipeline mode; set sex and affected status per member |
| **HPO phenotype** | Yes (≥1 term) | Typeahead against HPO (EBI OLS4-backed) |
| **Clinical history** | Yes | Onset age, consanguinity, family history, prior testing, free-text narrative |
| **VCF upload** | Yes (per member with sample) | In-browser header sniff (sample name, build); R2 presigned PUT |

Readiness is summarized in a sticky footer (pedigree · HPO · history · VCF count). **Run analysis** enables only when intake is complete.

### 3. Engine run
The edge API triggers the Python engine (Fly.io). Stages are cache-resumable in object storage:

1. VCF preprocess (QC, multi-allelic split, allele trim, GT filters)  
2. Joint merge + trio/family QC (Mendelian / de-novo confidence grading)  
3. Proband-carrier and rare-variant filters  
4. VEP + myvariant.info annotation (ClinVar, dbNSFP predictors, gnomAD AF)  
5. IndiGenomes / South Asian AF enrichment  
6. Gene info + HPO gene matching  
7. ACMG point classification (+ context criteria PP4 / PM3 / PP1 where evidence supports)  
8. South Asian reclassification proposals on VUS  

Live progress and log tail appear in the run monitor.

### 4. Workbench (`/cases/:id`)
Review the prioritized candidate set:

- **Inheritance tabs** — All / De novo / Comp het / Recessive / Dominant / Het inherited / X-linked / Reclassified  
- **Filters** — tier chips with live counts; “Phenotype match only”  
- **Clinical card** (drawer) — gene, transcript, exon, HGVS c./p., consequence, inheritance + confidence, OMIM, HPO matches, ClinVar (stars + conditions), ACMG fired criteria, family-call table, evidence ledger, population-AF panel, predictor gauges  
- **AI synopsis** — optional on-demand draft narrative (cached; never writes classification)  
- **Row selection** — check variants for report inclusion  

### 5. Report (`/cases/:id/report`)
Print-grade clinical report:

- **Page 1** — cover, patient details, clinical history, HPO table, selected findings, reclassification decisions, methods & limitations, signatory  
- **Pages 2…N** — one variant per page with clinical summary, gene prose, phenotype relevance, family genotypes, fired-only ACMG evidence, AFs, predictors, reclass decision  
- **Print/PDF** — browser print uses A4 layout with app chrome stripped  

Every signed report includes the **research-use / non-diagnostic** disclaimer.

---

## Typical clinical use cases

- Rare-disease diagnostic **review** workflows (pediatric and adult)  
- Clinical exome / genome **candidate shortlisting** for expert sign-off  
- Internal laboratory variant review meetings  
- Training and education in clinical genomics with a transparent ledger  
- Research on South Asian VUS burden and reclassification rates  

{: .warning }
**Out of scope for v1:** somatic/oncology panels, primary alignment, standalone CNV/SV calling as a primary product, pharmacogenomics star-alleles, and issuing clinical diagnoses. See [Limitations]({% link docs/limitations.md %}).

---

## Example: rare-disease trio

**Scenario.** A child with developmental delay, hypotonia, and seizures. Both parents available.

1. Select **Trio**  
2. Confirm pedigree (affected proband, unaffected parents); add HPO terms (e.g. HP:0001252 Seizure, HP:0001263 Global developmental delay, HP:0001290 Generalized hypotonia)  
3. Upload three germline VCFs; map sample names if needed  
4. Run analysis  
5. In the workbench, start with **De novo** and **Phenotype match only**; open high-priority P/LP and reclassified rows  
6. Adjudicate any South Asian reclass proposals  
7. Select reportable findings → generate report → human sign-off  

**Outcome.** Shortlisted variants with full evidence and inheritance context for the clinical geneticist — final diagnosis remains expert judgment plus confirmatory testing.

---

## Next steps

- [Data inputs]({% link docs/data-inputs.md %}) — file and phenotype requirements  
- [Variant interpretation]({% link docs/interpretation.md %}) — how ACMG and inheritance work  
- [South Asian reclassification]({% link docs/reclassification.md %}) — proposals and AF sources  
