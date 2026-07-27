# VariantGPT FAQ

End-user documentation site for **[VariantGPT](https://github.com/musicofthings/variantgpt-trios)** — a South Asian–aware clinical variant interpretation platform for trio, duo, and singleton germline cases.

This repository is a [Jekyll](https://jekyllrb.com) site using the [Just the Docs](https://just-the-docs.github.io/just-the-docs/) theme, published with GitHub Pages.

**Live docs:** [https://musicofthings.github.io/variantgpt-faq/](https://musicofthings.github.io/variantgpt-faq/)  
**Product repo:** [musicofthings/variantgpt-trios](https://github.com/musicofthings/variantgpt-trios)

## What’s covered

| Page | Content |
|---|---|
| [Home](index.md) | Product landing summary |
| [FAQ hub](docs/index.md) | Quick answers and topic index |
| [Getting started](docs/getting-started.md) | Pipelines and end-to-end workflow |
| [Data inputs](docs/data-inputs.md) | VCFs, pedigree, HPO, annotation sources |
| [Interpretation](docs/interpretation.md) | ACMG ledger, inheritance, AI synopsis |
| [Reclassification](docs/reclassification.md) | IndiGenomes / GenomeAsia proposals |
| [Validation](docs/validation.md) | ClinVar audit, Franklin diff, GIAB |
| [Governance](docs/governance.md) | Human-in-the-loop and audit |
| [Security](docs/security.md) | Auth, tenancy, PHI themes |
| [Limitations](docs/limitations.md) | Non-diagnostic disclaimer |

Content is aligned with the product README, PRD/TRD, security doc, and handover notes in `variantgpt-trios`.

## Local preview

Requires Ruby 3.x and Bundler.

```bash
bundle install
bundle exec jekyll serve
```

Open [http://localhost:4000/variantgpt-faq/](http://localhost:4000/variantgpt-faq/) (baseurl is `/variantgpt-faq`).

## Deploy

Pushes to `main` build and deploy via [GitHub Pages Actions](.github/workflows/pages.yml).

Repository settings → Pages → Build and deployment → Source: **GitHub Actions**.

## License

See [LICENSE](LICENSE). Documentation describes research-use software; clinical deployment requires local validation and governance.
