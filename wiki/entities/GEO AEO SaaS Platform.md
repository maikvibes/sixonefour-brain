---
type: entity
title: GEO AEO SaaS Platform
created: 2026-06-13
updated: 2026-06-13
tags:
  - wiki/entity
  - geo
  - saas
  - product
status: developing
related:
  - "[[Geo AEO Product Research]]"
  - "[[GEO SaaS Blueprint (4-Module Architecture)]]"
  - "[[Service-Matching MVP Platform]]"
  - "[[Agentic Commerce]]"
  - "[[geo_saas_blueprint]]"
sources:
  - "[[Geo AEO Product Research]]"
entity_type: product-concept
role: AI-search-visibility SaaS platform for the Vietnamese market — the second product concept in the sixonefour hackathon
---

# GEO AEO SaaS Platform

A proposed SaaS product that helps businesses optimize their visibility in
AI-powered search engines (ChatGPT, Perplexity, Google AI Overviews, Claude).
The product is the second concept explored in the [[sixonefour_hackathon]]
alongside the LMS career-pathway personalization tool.

## Product positioning

The platform targets the **Vietnamese and Southeast Asian market**, where AI
search adoption is booming but no local SaaS tool exists for GEO/AEO
optimization. See [[Vietnam GEO Localization and Code-Switching]].

## Architecture

Defined as a [[GEO SaaS Blueprint (4-Module Architecture)]]:

| Module | Function |
|--------|----------|
| 1. AI Visibility Tracker | Brand presence, citation rate, sentiment analysis in AI answers |
| 2. Crawler & Access Analytics | Bot traffic monitoring (JA3 fingerprints, WAF alerts) |
| 3. GEO-SFE Content Auditor | Structural scoring + llms.txt/schema generation |
| 4. Entity & Citation Intelligence | Reverse-engineering competitor citations, Earned Media strategy |

## Relationship to Module 5 (Agentic Commerce)

The [[Service-Matching MVP Platform]] and [[Agentic Commerce]] represent a
**pivot/extension** — Module 5 ("Agentic Booking & Service Matching") that
adds an agentic commerce layer on top of the 4-module audit/visibility core.
The MVP is scoped as a proof-of-concept.

> [!gap] How Module 5 integrates with Modules 1-4 is still open
> The 4-module blueprint is a visibility/audit tool; Module 5 is a
> marketplace/booking platform. Whether these are two separate products, or
> Module 5 is a "commerce" add-on to the audit core, has not been decided.

## Market segmentation

The platform must serve both [[SME vs Enterprise GEO Segmentation]]:

- **SME**: all-in-one, low-friction, automated (checklists, schema generation,
  actionable recommendations).
- **Enterprise**: SOC 2 Type II, RBAC, multi-brand management, REST API for
  BI tool integration, displacement checks.
