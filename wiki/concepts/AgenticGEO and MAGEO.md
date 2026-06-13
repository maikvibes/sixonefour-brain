---
type: concept
title: AgenticGEO and MAGEO
created: 2026-06-13
updated: 2026-06-13
tags:
  - wiki/concept
  - geo
  - agentic-ai
  - optimization
status: developing
related:
  - "[[GEO-SFE Structural Feature Engineering]]"
  - "[[Agentic Commerce]]"
  - "[[geo_technical_frameworks]]"
sources:
  - "[[Geo AEO Product Research]]"
confidence: medium
---

# AgenticGEO and MAGEO

Two research frameworks that frame GEO optimization as an agentic control
problem rather than a static heuristic task.

## AgenticGEO

Frames AI visibility optimization as a **content-conditioned control
problem**. Instead of applying fixed rewriting heuristics (which overfit and
break when LLMs update), a SaaS should integrate a **Co-Evolving Critic**
agent that:

1. Maintains a **MAP-Elites archive** of diverse rewriting strategies
2. Approximates real LLM feedback without costly external API calls
3. Selects the best rewriting strategy per text segment

This approach has a **sublinear regret bound** and achieves up to **46.4%**
average optimization improvement over baseline methods.

> [!note] arXiv: 2603.20213 — code at github.com/AIcling/agentic_geo

## MAGEO (Multi-Agent GEO)

Focuses on learning **reusable optimization strategies** rather than
optimizing case-by-case. Uses a **Twin Branch Evaluation Protocol** and a
**DSV-CF** metric to balance semantic visibility against citation fidelity.

> [!note] arXiv: 2604.19516

## Relevance to the SaaS blueprint

The Co-Evolving Critic concept should be integrated into the product engine
to differentiate from keyword-checking tools. The agent would be fine-tuned
on Vietnamese-language data for the local market — see
[[Vietnam GEO Localization and Code-Switching]].
