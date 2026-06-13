---
type: source
created: 2026-06-13
tags: [mvp, architecture, agentic-commerce, geo-aeo]
---

# Source: MVP Service-Matching Architecture (Sequence Diagram)

**What it is:** A sequence diagram pasted by the user on 2026-06-13, describing the end-to-end MVP flow for "the product I'm trying to build." Raw source: `.raw/mvp-service-matching-architecture-2026-06-13.md`.

> [!key-insight] Resolved — this is Module 5 of the GEO/AEO blueprint
> The user confirmed (2026-06-13) this diagram is a **pivot/extension of the GEO/AEO product**: **Module 5, "Agentic Booking & Service Matching"** in [[geo_saas_blueprint]]. It's scoped as a **simple proof-of-concept MVP** to validate that the agentic-booking loop works end-to-end in production — not a full Enterprise-ready build yet. See [[Agentic Commerce]] for the framing (Modules 1–4 optimize for being *cited*; Module 5 optimizes for being *selected and booked* by an AI agent acting for an end user).

## The three phases

### 1. Seller Onboarding & Data Provisioning
Seller submits provider info via NLP → Platform requests clarification → Seller supplies clarification → Platform persists **Provider Capabilities** to the DB.
Detail: [[Provider Capability Provisioning]]

### 2. User Intent & Agent Orchestration
End User expresses a need to their Agent → Agent requests Service Matching from the Platform (passing User Profile + semantic search over Service Providers) → Platform returns clarified options → Agent presents a picked provider (time, location) to the User → User confirms.
Detail: [[Agent-Mediated Service Matching]]

### 3. Booking & Fulfillment
Agent confirms the booking with the Platform → Platform logs the transaction/commits the order to the DB → Platform notifies the Seller.
Detail: [[Booking and Fulfillment Flow]]

## The diagram

```mermaid
sequenceDiagram
    participant User as Ng. dùng (End User)
    participant Agent as Ng. dùng (Agent)
    participant Seller as Ng. bán (Seller)
    participant Platform as Platform (SaaS / AI)
    participant DB as DB (Database)

    Note over Seller, Platform: Seller Onboarding & Data Provisioning
    Seller->>Platform: Cung cấp thông tin PV / MVP (NLP)
    Platform-->>Seller: Request Clarification
    Seller->>Platform: Clarification Info
    Platform->>DB: Save / Update Provider Capabilities

    Note over User, Platform: User Intent & Agent Orchestration
    User->>Agent: Xử lý nhu cầu / DV_M (Service Match)
    activate Agent
    Agent->>Platform: Request Service Matching<br/>(incl. User Profile, Semantic Search, Service Providers)
    activate Platform
    Platform-->>Agent: Clarify Options / Results
    Agent->>User: Present Pick Provider (Time, Loc)
    User-->>Agent: Confirm Pick / Selection

    Note over Agent, DB: Booking & Notification
    Agent->>Platform: Confirm Booking Request
    Platform->>DB: Log Transaction / Commit Order
    Platform->>Seller: Notify Booking
    deactivate Platform
    deactivate Agent
```

## Entities and concepts touched
- [[Service-Matching MVP Platform]] — the Platform/DB system itself
- [[Provider Capability Provisioning]]
- [[Agent-Mediated Service Matching]]
- [[Booking and Fulfillment Flow]]
- [[Agentic Commerce]]

## Related Notes
- [[geo_saas_blueprint]] — existing 4-module GEO/AEO SaaS architecture; see open question above
- [[geo_aeo_research/README|GEO AEO Product Research README]]
- [[ai_enabled_personalization]] — embeddings/semantic search techniques relevant to [[Agent-Mediated Service Matching]]
- [[practical_ai_recommendations]] — HITL clarification loops relevant to [[Provider Capability Provisioning]]
