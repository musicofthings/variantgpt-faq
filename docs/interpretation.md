---
title: Variant Interpretation
parent: VariantGPT FAQ
nav_order: 3
---

## Interpretation Philosophy

VariantGPT follows **evidence synthesis**, not automated classification.

It aggregates data from trusted sources and presents it in a structured, explainable manner for expert review.

---

## Germline Variant Interpretation

Aligned with **ACMG/AMP principles**, VariantGPT evaluates:

- Population frequency (e.g. gnomAD)
- Disease association (e.g. OMIM, ClinVar)
- Computational predictions
- Phenotype concordance

---

## Example: Germline Variant

**Variant**
- Gene: SCN1A
- Variant: Missense, rare

**VariantGPT output**
- Known disease association: Dravet syndrome
- Phenotype match: High
- Population frequency: Extremely low

**Clinician action**
- Review primary evidence
- Confirm inheritance
- Decide final classification

---

## Somatic Variant Interpretation

For somatic variants, evidence is contextualized based on:

- Tumor type
- Variant actionability
- Known therapeutic relevance

VariantGPT does **not** assign treatment recommendations.

---

## Explainability

Every prioritization includes:
- Explicit rationale
- Source citations
- Clear evidence boundaries

This supports auditability and MDT discussion.
