---
type: concept
created: 2026-06-13
tags: [agentic-commerce, geo-aeo, agents, synthesis]
---

# Agentic Commerce

**What it is:** A synthesis concept connecting [[mvp-service-matching-architecture|the MVP architecture]] to the vault's existing GEO/AEO research ([[geo_saas_blueprint]], [[geo_aeo_fundamentals]]). Not present in either source verbatim — this page explains *why* the MVP is **Module 5 ("Agentic Booking & Service Matching")** of [[geo_saas_blueprint]], as confirmed by the user on 2026-06-13.

## The framing
GEO/AEO research (see [[geo_aeo_fundamentals]]) is about a business being **selected and absorbed as a citation** by an AI system answering a user's query — the AI is an intermediary between the user's intent and the business's content.

[[mvp-service-matching-architecture|The MVP diagram]] describes a structurally similar pattern, but for **transactions** instead of **information**:
- A **Seller** provisions structured "Provider Capabilities" (≈ a business making itself legible/citable to an AI system) — see [[Provider Capability Provisioning]].
- An **Agent**, acting for an End User, queries the [[Service-Matching MVP Platform|Platform]] and picks a provider — the agent's "pick" is the commerce-side analog of an LLM's "citation."
- The outcome is a **booking** (see [[Booking and Fulfillment Flow]]) rather than a citation in generated text.

In other words: GEO/AEO optimizes for *"will the AI mention/cite my business when answering a question?"* — Agentic Commerce, as modeled here, optimizes for *"will the AI agent select and book my service when fulfilling a user's request?"*

## Resolution: Module 5, scoped as a proof-of-concept
[[geo_saas_blueprint]]'s original 4 modules (Visibility Tracker, Crawler Analytics, GEO-SFE Auditor, Citation Intelligence) serve "marketers measuring AI visibility." **Module 5 (this MVP)** adds a transactional matching/booking layer whose audience is "service businesses getting booked through AI agents."

The user has scoped Module 5 deliberately small — a **proof-of-concept MVP** intended to prove the agentic-booking loop (Provisioning → Matching → Booking, see [[mvp-service-matching-architecture]]) can work in production, *before* tackling Enterprise Readiness (SOC 2, RBAC, multi-brand — see [[geo_saas_blueprint]]'s "Enterprise Readiness" section), which Module 5 does not need to meet for the PoC.

## What "PoC scope" implies for Module 5
- The open questions in [[Provider Capability Provisioning]], [[Agent-Mediated Service Matching]], and [[Booking and Fulfillment Flow]] (data schema, payment, race conditions, agent identity) don't all need answers for a PoC — pick the smallest set that lets the 3-phase loop run end-to-end with one Seller, one Agent, one User.
- [[Service-Matching MVP Platform]]'s "Naming" question can stay deferred; PoC code/docs can keep using "Module 5" / "Service-Matching MVP Platform" as working names.
- This scoping should feed directly into [[00_problem_statement]] (the problem statement should describe the *general* GEO/AEO product, with Module 5 as the part being prototyped first) and [[07_prototype]] (Module 5's 3 phases map to 3 prototype screens/flows).

## Related Notes
- [[mvp-service-matching-architecture]]
- [[geo_saas_blueprint]]
- [[geo_aeo_fundamentals]]
- [[Service-Matching MVP Platform]]
- [[Provider Capability Provisioning]]
- [[Agent-Mediated Service Matching]]
- [[Booking and Fulfillment Flow]]
