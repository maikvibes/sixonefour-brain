---
type: concept
title: Citation Selection and Absorption
created: 2026-06-13
updated: 2026-06-13
tags:
  - wiki/concept
  - geo
  - citations
status: developing
related:
  - "[[SEO vs AEO vs GEO]]"
  - "[[GEO-SFE Structural Feature Engineering]]"
  - "[[GEO SaaS Blueprint (4-Module Architecture)]]"
sources:
  - "[[Geo AEO Product Research]]"
confidence: high
---

# Citation Selection and Absorption

The two-stage framework for measuring how AI search engines use content.
Most organizations track only the first stage, leading to misleading
visibility assessments.

## Stage 1: Citation Selection

When an AI platform receives a query, it retrieves and selects a set of
reference sources. This decision is driven primarily by:

- **Brand Authority** — recognition and trust signals
- **Earned Media** — presence on Reddit, Quora, Wikipedia, analyst reports
- **Domain context** — language and topical alignment

AI models show systematic bias toward **independent, authoritative sources**
over direct brand content. If a site doesn't pass this authority filter, it
never enters the model's context window.

## Stage 2: Citation Absorption

Being selected as a source does **not** guarantee the content is actually
used. Absorption measures how much a selected source contributes — wording,
data points, structure, or factual basis — to the final AI answer.

A document can appear in footnotes but contribute **zero** to the answer text.
High-absorption pages tend to have:
- Clear information structure
- Deep semantic alignment with the query
- Extractable fact blocks (definitions, comparison tables, step-by-step
  procedures)

## Platform divergence

Empirical data from the geo-citation-lab dataset (21,000+ citations):

- **Perplexity, Google AI Overviews**: cite broadly but absorb shallowly
- **ChatGPT**: cites fewer sources but absorbs more deeply from each

## Implications for SaaS design

A GEO SaaS must have **separate modules** for each stage:
- **Selection module**: external reputation management, crawler tracking
- **Absorption module**: technical content structure optimization (see
  [[GEO-SFE Structural Feature Engineering]])
