---
type: concept
title: Bot Governance and Crawler Analytics
created: 2026-06-13
updated: 2026-06-13
tags:
  - wiki/concept
  - geo
  - security
  - crawlers
status: developing
related:
  - "[[Machine-Readability for AI (llms.txt)]]"
  - "[[GEO SaaS Blueprint (4-Module Architecture)]]"
sources:
  - "[[Geo AEO Product Research]]"
confidence: high
---

# Bot Governance and Crawler Analytics

Monitoring and managing AI crawler access to ensure content is discoverable
without compromising security.

## The bot distinction problem

The same AI provider runs **different bots for different purposes**:

- **OpenAI's GPTBot** — collects data for long-term model training
- **OpenAI's OAI-SearchBot** — real-time search retrieval for
  SearchGPT/ChatGPT Search

Many businesses block all OpenAI bots in `robots.txt`, inadvertently
**removing themselves from AI search results entirely**.

Other critical bots: `ClaudeBot` (Anthropic), `PerplexityBot`, `GoogleOther`,
`GoogleOther-Extended`.

## Technical approach

- **JA3 fingerprinting** — TLS handshake fingerprinting to identify bot
  traffic at the network level, beyond User-Agent strings
- **Server log / CDN log analysis** — monitor which AI bots are crawling
  which pages
- **WAF monitoring** — alert if the web application firewall returns HTTP 403
  or 503 to critical AI bots
- **robots.txt audit** — verify per-bot rules are correct: block training
  bots (GPTBot) but allow search bots (OAI-SearchBot)

## Role in the SaaS

Module 2 of the [[GEO SaaS Blueprint (4-Module Architecture)]] — the
**AI Crawler & Access Analytics** module — provides a specialized interface
for bot traffic analysis, crawl gap detection on high-conversion pages, and
WAF misconfiguration alerts.
