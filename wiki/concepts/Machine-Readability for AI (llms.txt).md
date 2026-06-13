---
type: concept
title: Machine-Readability for AI (llms.txt)
created: 2026-06-13
updated: 2026-06-13
tags:
  - wiki/concept
  - geo
  - technical
  - llms-txt
status: developing
related:
  - "[[Bot Governance and Crawler Analytics]]"
  - "[[GEO-SFE Structural Feature Engineering]]"
  - "[[geo_technical_frameworks]]"
sources:
  - "[[Geo AEO Product Research]]"
confidence: high
---

# Machine-Readability for AI (llms.txt)

The set of technical standards that make content accessible and digestible
for LLM-based search engines.

## llms.txt protocol

A proposed industry standard (analogous to `robots.txt` but for content
discovery): a plain-text or Markdown file at the domain root
(`domain.com/llms.txt`) that provides a clean data map, stripping all
JavaScript and CSS. This reduces **token cost** for LLMs during retrieval
and generation.

Standard structure:
```markdown
# Brand Name
> One-paragraph positioning statement

## Core Pages
- [Page Title](url) — 1-2 sentence description
```

Adopted by Stripe, Vercel, and Anthropic. A **must-have feature** for any
modern GEO SaaS — auto-generate and sync with the CMS.

### llms-full.txt

An extended version with full page content in markdown, for deeper LLM
processing.

## Schema Markup (JSON-LD)

Structured data should shift from serving ranking algorithms to supporting
**context-aware extraction** by AI. Priority schemas:

- **FAQPage** — direct question-answer pairs
- **Article** with `dateModified` — freshness signal (3.2x citation boost on
  Perplexity)
- **Organization**, **Product**, **Author** — entity consistency
  reinforcement

## Role in the SaaS

Module 3 of the [[GEO SaaS Blueprint (4-Module Architecture)]] — the
**GEO-SFE Content Auditor** — should auto-generate and validate `llms.txt`,
`llms-full.txt`, and JSON-LD schema markup.
