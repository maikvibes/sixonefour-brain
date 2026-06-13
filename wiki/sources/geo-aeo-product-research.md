---
type: source
title: GEO AEO Product Research
created: 2026-06-13
updated: 2026-06-13
tags:
  - wiki/source
  - geo
  - aeo
  - saas
  - vietnam
status: developing
related:
  - "[[GEO AEO SaaS Platform]]"
  - "[[SEO vs AEO vs GEO]]"
  - "[[Citation Selection and Absorption]]"
  - "[[SME vs Enterprise GEO Segmentation]]"
  - "[[GEO-SFE Structural Feature Engineering]]"
  - "[[AgenticGEO and MAGEO]]"
  - "[[Machine-Readability for AI (llms.txt)]]"
  - "[[Bot Governance and Crawler Analytics]]"
  - "[[Vietnam GEO Localization and Code-Switching]]"
  - "[[GEO SaaS Blueprint (4-Module Architecture)]]"
  - "[[geo_saas_blueprint]]"
  - "[[Agentic Commerce]]"
sources:
  - "[[.raw/geo-aeo-product-research-2026-06-13.md]]"
source_type: research-report
confidence: high
key_claims:
  - "The search ecosystem has shifted from ranking-based retrieval to LLM-based synthesis, driving 94% of CMOs to increase AI visibility budgets."
  - "SEO, AEO, and GEO are distinct disciplines: SEO targets traditional SERPs via keyword ranking; AEO targets answer boxes/voice via single-answer extraction; GEO targets LLM synthesis via citation and absorption."
  - "Citation in AI search engines is a two-stage process — Citation Selection (being chosen as a source) and Citation Absorption (having content actually incorporated into the answer) — and most organizations only track the first."
  - "SMEs face resource constraints and need all-in-one, low-friction tools with automated checklists and schema generation; Enterprises face technical debt, JS rendering issues, and require SOC 2, RBAC, multi-brand management, and API export."
  - "GEO-SFE (Structural Feature Engineering) shows that physical text structure — macro (Answer-First), meso (40-60 word information chunks), and micro (tables, numbered lists) — independently drives citation behavior, improving citation rate by 17.3%."
  - "AgenticGEO and MAGEO frame GEO optimization as a content-conditioned control problem using co-evolving critics and reusable strategy learning, achieving up to 46.4% optimization gains over baselines."
  - "llms.txt is an emerging standard for machine-readable content maps, alongside structured data (Schema markup) and bot governance (JA3 fingerprinting, WAF monitoring)."
  - "In Vietnam, LLM code-switching and weak Vietnamese NLP create a 'translation loop' where AI retrieves English sources and translates back, potentially losing 50% of addressable market for Vietnamese-only content — demanding a dual-language domain strategy."
  - "The proposed 4-module SaaS blueprint covers: (1) AI Visibility Tracker, (2) Crawler & Access Analytics, (3) GEO-SFE Content Auditor, (4) Entity & Citation Intelligence."
---

# GEO AEO Product Research

Source: `.raw/geo-aeo-product-research-2026-06-13.md` — a 234-line
research synthesis in Vietnamese covering the GEO/AEO product landscape,
technical frameworks, market segmentation, Vietnam-specific localization, and
a 4-module SaaS architecture blueprint.

## What the source covers

This is a structured research report with seven major sections:

1. **The paradigm shift** — SEO → AEO → GEO, the "zero-click internet,"
   and why AI visibility is now a board-level concern.
2. **Citation mechanics** — the two-stage [[Citation Selection and Absorption]]
   framework; why being cited ≠ being absorbed.
3. **Market segmentation** — the deep divide between [[SME vs Enterprise GEO
   Segmentation]] needs, summarized in a comparison table.
4. **Technical frameworks** — [[GEO-SFE Structural Feature Engineering]]
   (macro/meso/micro structure scoring), [[AgenticGEO and MAGEO]] (agent-
   based optimization), and [[Machine-Readability for AI (llms.txt)]]
   standards.
5. **Bot governance** — [[Bot Governance and Crawler Analytics]] (GPTBot vs
   OAI-SearchBot distinction, JA3 fingerprinting, WAF monitoring).
6. **Vietnam localization** — [[Vietnam GEO Localization and Code-Switching]],
   dual-language domain strategy, Vietnamese NLP maturity gaps, local
   authority signals (Facebook communities, Shopee, Lazada) vs. global ones
   (Reddit, Wikipedia).
7. **SaaS blueprint** — [[GEO SaaS Blueprint (4-Module Architecture)]],
   including Enterprise Readiness requirements (SOC 2, SSO, RBAC, REST API).

## How this connects to existing wiki

The source is the foundation for the GEO/AEO product concept that was already
partially mapped in `contexts/geo_aeo_research/`. The existing
[[geo_saas_blueprint]] page in contexts was already cross-referenced from the
MVP ingest (see [[Agentic Commerce]]). This source adds the **product
research depth** — market data, technical frameworks, and the 4-module
architecture — that the context pages drew from but the wiki had not yet
captured as a formal source.

## Section coverage matrix

| Section | Source lines | Wiki concept page |
|---------|-------------|-------------------|
| Paradigm shift + SEO/AEO/GEO comparison | 1–17 | [[SEO vs AEO vs GEO]] |
| Citation Selection vs Absorption | 18–27 | [[Citation Selection and Absorption]] |
| SME vs Enterprise segmentation | 28–55 | [[SME vs Enterprise GEO Segmentation]] |
| GEO-SFE framework | 56–71 | [[GEO-SFE Structural Feature Engineering]] |
| AgenticGEO + MAGEO | 72–79 | [[AgenticGEO and MAGEO]] |
| Machine-readability + llms.txt + schema | 80–89 | [[Machine-Readability for AI (llms.txt)]] |
| Bot governance | 86–88 | [[Bot Governance and Crawler Analytics]] |
| Vietnam localization | 90–103 | [[Vietnam GEO Localization and Code-Switching]] |
| 4-module SaaS blueprint | 104–116 | [[GEO SaaS Blueprint (4-Module Architecture)]] |
| Enterprise readiness | 116 | (folded into blueprint page) |
