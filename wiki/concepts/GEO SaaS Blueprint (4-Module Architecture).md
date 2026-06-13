---
type: concept
title: GEO SaaS Blueprint (4-Module Architecture)
created: 2026-06-13
updated: 2026-06-13
tags:
  - wiki/concept
  - geo
  - saas
  - architecture
status: developing
related:
  - "[[GEO AEO SaaS Platform]]"
  - "[[SME vs Enterprise GEO Segmentation]]"
  - "[[geo_saas_blueprint]]"
  - "[[Agentic Commerce]]"
sources:
  - "[[Geo AEO Product Research]]"
confidence: high
---

# GEO SaaS Blueprint (4-Module Architecture)

A modular architecture for an AI-search-visibility SaaS, synthesized from
analysis of existing platforms (Scrunch, Profound, xSeek, SE Visible,
Otterly).

## The four modules

### 1. AI Visibility & Share of Voice Tracker

- Import and classify queries (prompts) by persona/funnel stage
- Auto-retrieve results from LLMs (ChatGPT, Claude, Gemini, Perplexity)
- Quantify brand presence, citation rate, and sentiment in AI answers
- **Differentiator**: converts data into action items, not just raw metrics

### 2. AI Crawler & Access Analytics

- Server log / CDN edge log analysis (e.g., Cloudflare)
- Bot filtering via [[Bot Governance and Crawler Analytics|JA3 fingerprints]]
- Detect WAF misconfigurations blocking AI bots
- Identify crawl gaps on high-conversion pages

### 3. GEO-SFE Content Auditor & Compiler

- NLP-based scoring against [[GEO-SFE Structural Feature Engineering]]
- Auto-generate and validate [[Machine-Readability for AI (llms.txt)|llms.txt
  / llms-full.txt]]
- Configure Schema JSON-LD
- **Differentiator**: acts as a structure guide, not an AI content
  generator — avoids "AI slop" issues

### 4. Entity & Citation Intelligence

- Reverse-engineer third-party URLs most cited by LLMs for a given industry
  keyword
- Identify competitor Earned Media strategies (why competitor X was chosen
  by AI — displacement check)
- Direct digital PR targeting toward high-citation sources

## Enterprise readiness layer

For the enterprise tier: SOC 2 Type II, SSO, multi-level RBAC (for agencies
managing multiple brands), REST API for BI tool integration (Looker,
Tableau).

## Module 5 — Agentic Commerce

The [[Agentic Commerce]] and [[Service-Matching MVP Platform]] represent a
fifth module: agentic booking and service matching. Currently scoped as a
PoC. See that page for the open product-direction question.

## Context cross-reference

See `contexts/geo_aeo_research/[[geo_saas_blueprint]]` for the original
research writeup that this wiki page formally catalogs.
