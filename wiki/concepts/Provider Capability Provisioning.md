---
type: concept
created: 2026-06-13
tags: [mvp, architecture, onboarding, nlp]
---

# Provider Capability Provisioning

**What it is:** Phase 1 of [[mvp-service-matching-architecture|the MVP architecture]] — how a Seller's offering gets turned into structured data the [[Service-Matching MVP Platform|Platform]] can match against later.

## Flow
1. **Seller → Platform:** Seller provides their info (described in the diagram as "PV / MVP (NLP)") — likely a free-text description of who they are and what services they offer, parsed via NLP.
2. **Platform → Seller:** Platform requests clarification — the NLP extraction is presumably incomplete or ambiguous on first pass, so the Platform asks follow-up questions.
3. **Seller → Platform:** Seller supplies the clarification info.
4. **Platform → DB:** Platform saves/updates **Provider Capabilities**.

## Why this loop matters
A single NLP pass over an unstructured seller description is unlikely to reliably produce a complete, structured capability record (service categories, locations, time availability, pricing, constraints). The explicit **clarification round-trip** is the mechanism that closes that gap — this is a human-in-the-loop (HITL) pattern. See [[practical_ai_recommendations]] for why HITL clarification loops are recommended over fully-automatic extraction for early-stage AI products.

## Open questions
- What does a "Provider Capability" record actually contain? (service type, geography, schedule/availability, pricing model, certifications?)
- Is clarification a single round-trip, or can it loop multiple times until the Platform has enough confidence?
- Does this onboarding flow map to any existing case study in the vault — e.g. structured-data extraction parallels [[geo_technical_frameworks]]'s discussion of schema/llms.txt generation, but for *service providers* rather than *web content*.

## Related Notes
- [[mvp-service-matching-architecture]] — source diagram (Phase 1)
- [[Service-Matching MVP Platform]] — the system that owns the Provider Capabilities store
- [[Agent-Mediated Service Matching]] — Phase 2, which queries this data
- [[practical_ai_recommendations]] — HITL design pattern this loop implements
- [[geo_technical_frameworks]] — analogous structured-data extraction in the GEO/AEO domain
