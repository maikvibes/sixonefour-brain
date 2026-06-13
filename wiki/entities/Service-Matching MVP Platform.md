---
type: entity
entity_type: product
created: 2026-06-13
tags: [mvp, architecture, agentic-commerce]
---

# Service-Matching MVP Platform

**What it is:** Working name for **Module 5 ("Agentic Booking & Service Matching")** of the GEO/AEO SaaS — see [[geo_saas_blueprint]] and [[Agentic Commerce]]. Defined in [[mvp-service-matching-architecture|the MVP sequence diagram]] as a system sitting between three other actors — an End User, that user's **Agent**, and a **Seller** (service provider) — and backed by a DB. Scoped as a **proof-of-concept MVP**: prove the loop works in production before Enterprise hardening. No formal product name has been chosen yet; the [[00_problem_statement]] in the hackathon project is still a blank template.

## Core responsibilities (derived from the diagram)
1. **Provider Capability Registry** — ingest free-text seller descriptions via NLP, run a clarification loop, and persist structured "Provider Capabilities" to the DB. See [[Provider Capability Provisioning]].
2. **Semantic Service Matching** — given a User Profile + a natural-language need (relayed by the Agent), search across registered Service Providers and return clarified options. See [[Agent-Mediated Service Matching]].
3. **Booking & Transaction Ledger** — accept booking confirmations from the Agent, commit orders to the DB, and notify the Seller. See [[Booking and Fulfillment Flow]].

## Open design questions
- **Naming** — the product has no name yet. Can stay deferred for the PoC ("Module 5" / "Service-Matching MVP Platform" as working names); should be settled before the [[06_prd|PRD]] / [[08_pitch_deck|pitch deck]] artifacts are written.
- **Provider Capabilities schema** — what fields make up a "capability" record (service type, location, time slots, pricing, etc.)? Not specified in the diagram — for the PoC, pick the minimal schema that supports one Seller end-to-end.
- **Agent identity** — is "Agent" a first-party AI assistant the Platform provides, or any third-party AI agent (ChatGPT, Claude, etc.) integrating via an API/MCP-style interface? This materially changes the integration surface (see [[ai_assisted_development]] for agent-tooling patterns). For the PoC, a first-party stub Agent is the simplest path.

## Related Notes
- [[mvp-service-matching-architecture]] — source sequence diagram
- [[Provider Capability Provisioning]]
- [[Agent-Mediated Service Matching]]
- [[Booking and Fulfillment Flow]]
- [[Agentic Commerce]] — Module 5 framing relative to [[geo_saas_blueprint]]
- [[geo_saas_blueprint]] — parent GEO/AEO SaaS blueprint (this Platform = Module 5)
- [[06_prd]] — PRD template this entity's scope should eventually be written into
