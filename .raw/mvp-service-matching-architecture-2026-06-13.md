---
source_type: pasted
fetched: 2026-06-13
title: MVP Service-Matching Architecture — Sequence Diagram
---

# MVP Service-Matching Architecture — Sequence Diagram

Pasted directly by the user on 2026-06-13 as "the requirements for the MVP" of the product. Mermaid sequence diagram covering five participants: End User, Agent (acting on behalf of the user), Seller (service provider), Platform (SaaS/AI), and DB.

```mermaid
sequenceDiagram
    participant User as Ng. dùng (End User)
    participant Agent as Ng. dùng (Agent)
    participant Seller as Ng. bán (Seller)
    participant Platform as Platform (SaaS / AI)
    participant DB as DB (Database)

    %% --- Seller Provisioning & Clarification Phase ---
    Note over Seller, Platform: Seller Onboarding & Data Provisioning
    Seller->>Platform: Cung cấp thông tin PV / MVP (NLP)
    Platform-->>Seller: Request Clarification
    Seller->>Platform: Clarification Info
    Platform->>DB: Save / Update Provider Capabilities

    %% --- User Request & Agent Orchestration Phase ---
    Note over User, Platform: User Intent & Agent Orchestration
    User->>Agent: Xử lý nhu cầu / DV_M (Service Match)
    activate Agent

    Agent->>Platform: Request Service Matching<br/>(incl. User Profile, Semantic Search, Service Providers)
    activate Platform

    Platform-->>Agent: Clarify Options / Results
    Agent->>User: Present Pick Provider (Time, Loc)
    User-->>Agent: Confirm Pick / Selection

    %% --- Booking & Fulfillment Phase ---
    Note over Agent, DB: Booking & Notification
    Agent->>Platform: Confirm Booking Request
    Platform->>DB: Log Transaction / Commit Order
    Platform->>Seller: Notify Booking
    deactivate Platform
    deactivate Agent
```

## Glossary of abbreviated/Vietnamese terms (working interpretation — to confirm)
- **Ng. dùng** — "Người dùng" = User/person.
- **Ng. bán** — "Người bán" = Seller/provider.
- **PV** — likely "Provider" (provider profile/info). To confirm with user.
- **MVP (in "PV / MVP")** — likely shorthand the user used for "minimum viable profile/listing" the Seller submits, distinct from the product-level "MVP" this whole diagram defines. To confirm.
- **DV_M** — likely "Dịch Vụ - Match" (Service Match). Matches the "Service Matching" language used later in the diagram.
- **Xử lý nhu cầu** — "Process [the] need" — the End User expressing a request/intent to their Agent.
