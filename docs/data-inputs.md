---
title: Data Inputs
parent: VariantGPT FAQ
nav_order: 2
---

## Supported Genomic Inputs

VariantGPT currently supports:

- **VCF files**
  - Germline
  - Somatic
- Reference genomes:
  - hg19 / GRCh37
  - hg38 / GRCh38

The platform is optimized for **annotated clinical VCFs** generated from accredited laboratory pipelines.

---

## Phenotype Input (HPO)

Phenotype information can be provided using **Human Phenotype Ontology (HPO)** terms.

Providing phenotype data significantly improves variant prioritization accuracy.

---

## Example: With vs Without Phenotype

**Without phenotype**
- Thousands of variants must be reviewed manually
- Incidental findings may rank highly

**With phenotype**
- Variants relevant to the clinical presentation are prioritized
- Diagnostic yield improves
- Review time is reduced

---

## Data Quality Considerations

VariantGPT assumes:
- Correct genome build selection
- High-quality variant calling
- Proper sample handling upstream

Poor input quality will reduce output reliability.
