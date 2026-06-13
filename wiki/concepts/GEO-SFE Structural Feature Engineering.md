---
type: concept
title: GEO-SFE Structural Feature Engineering
created: 2026-06-13
updated: 2026-06-13
tags:
  - wiki/concept
  - geo
  - content-structure
  - technical
status: developing
related:
  - "[[Citation Selection and Absorption]]"
  - "[[Machine-Readability for AI (llms.txt)]]"
  - "[[geo_technical_frameworks]]"
sources:
  - "[[Geo AEO Product Research]]"
confidence: high
---

# GEO-SFE (Structural Feature Engineering)

A framework proving that a document's **physical structure** — independent of
semantic content — is the strongest driver of AI citation behavior. Applying
structural optimization consistently improves citation rate by **17.3%** and
perceptual quality by **18.5%** across major generative engines.

## Three structural levels

### Macro-structure (document architecture)

AI bots prioritize **Answer-First** organization: the first 1-2 sentences
below a heading must directly answer the core question before expanding into
context and evidence. A SaaS tool should scan headings (H1, H2, H3) and
verify this pattern. Compliance increases AI citation probability by **40%**.

### Meso-structure (information chunking)

LLMs have context-window limits during generation and perform an **"Island
Test"** on each text block — assessing whether it can stand alone
semantically. A SaaS tool should flag overly long blocks and recommend
splitting into **40-60 word segments** with independent semantic meaning.

### Micro-structure (visual emphasis)

AI is highly sensitive to structured formats. Text containing specifications,
features, or comparisons should be converted to **tables** or **numbered
lists** rather than prose paragraphs.

## Role in the SaaS

Module 3 of the [[GEO SaaS Blueprint (4-Module Architecture)]] is the
**GEO-SFE Content Auditor** — a static parser that scores content against
all three structural levels and recommends specific changes. It acts as a
structure guide, not an AI content generator (avoiding "AI slop" issues
common in tools like Surfer AI or Writesonic).
