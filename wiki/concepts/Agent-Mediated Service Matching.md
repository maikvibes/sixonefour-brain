---
type: concept
created: 2026-06-13
tags: [mvp, architecture, semantic-search, personalization, agents]
---

# Agent-Mediated Service Matching

**What it is:** Phase 2 of [[mvp-service-matching-architecture|the MVP architecture]] — the core "demand fulfillment" loop. The End User never talks to the [[Service-Matching MVP Platform|Platform]] directly; their **Agent** does, on their behalf.

## Flow
1. **User → Agent:** User expresses a need ("Xử lý nhu cầu" — process the need), framed in the diagram as a "DV_M (Service Match)" request.
2. **Agent → Platform:** Agent requests Service Matching, passing along the User Profile, and the Platform performs semantic search over registered Service Providers (built up via [[Provider Capability Provisioning]]).
3. **Platform → Agent:** Platform returns clarified options/results — implying the Platform may also ask the *Agent* clarifying questions, mirroring the clarification loop in Phase 1.
4. **Agent → User:** Agent presents a picked provider to the User, including time and location.
5. **User → Agent:** User confirms the pick/selection.

## Why this matters
This is the point where [[Service-Matching MVP Platform|the Platform]]'s value proposition is realized: turning a loosely-expressed user need + a user profile into a small, ranked set of concrete provider options. Two existing vault concepts are directly relevant:
- **Semantic search** over providers is the same family of technique discussed in [[ai_enabled_personalization]] (embeddings-based matching) and in [[search_and_recommendations/overview|the search & recommendations overview]] — but applied to *providers* rather than *content*.
- **Personalization via User Profile** — ranking/filtering provider options against a user profile is squarely the [[personalization_impact/what_is_personalization|personalization]] domain already documented in this vault; [[roi_and_user_impact]] documents the conversion lift this kind of relevance typically produces.

## Open questions
- What's in the "User Profile" — explicit preferences, behavioral history, or both?
- Does the Platform return ranked options to the Agent, or does the Agent do its own re-ranking/filtering before presenting to the User?
- The "Clarify Options / Results" return step (Platform → Agent) suggests the Platform may need *more* from the Agent before it can match — is this the same clarification mechanism as [[Provider Capability Provisioning]], or a distinct one?
- Cold-start: how are new Sellers (with thin Provider Capability records) surfaced before they accumulate bookings/reviews? See [[product_design_implications]] for the vault's existing cold-start discussion.

## Related Notes
- [[mvp-service-matching-architecture]] — source diagram (Phase 2)
- [[Provider Capability Provisioning]] — Phase 1, populates the data this phase searches
- [[Booking and Fulfillment Flow]] — Phase 3, what happens after the User confirms
- [[Service-Matching MVP Platform]]
- [[ai_enabled_personalization]] — embeddings/semantic matching techniques
- [[search_and_recommendations/overview|overview]] — search-as-product-interface framing
- [[roi_and_user_impact]] — conversion/ROI evidence for relevance-driven matching
- [[product_design_implications]] — cold-start and transparency considerations
