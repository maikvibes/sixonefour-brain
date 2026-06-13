---
type: source
created: 2026-06-13
updated: 2026-06-13
sources: .raw/searchify-module5-poc-specification-2026-06-13.md
source_type: specification
key_claims:
  - Module 5 is a single-session, happy-path PoC for agentic booking and service matching
  - Three-phase loop: Provider Capability Provisioning, Agent-Mediated Service Matching, Booking & Fulfillment
  - Schema uses category-agnostic design with open attributes jsonb for service-specific fields
  - Extraction Agent and Clarification Agent cap at 2 rounds before falling back to best-effort
  - Tech stack: React 19 + Vite, NestJS 11, Supabase (Postgres + pgvector), OpenAI API
  - Core testing is manual end-to-end run-through; one NestJS e2e smoke test with mocked OpenAI
tags: [searchify, module5, specification, agentic-commerce, service-matching, poc]
status: mature
---

# Searchify Module 5 PoC Specification

**Source:** `SPEC.md` from `Searchify/` project directory
**Date:** 2026-06-13
**Scope:** Single-session, happy-path proof-of-concept for Module 5 ("Agentic Booking & Service Matching")

## Overview

Module 5 is the **third and final component** of the GEO/AEO SaaS blueprint (see [[Agentic Commerce]]). The spec defines a minimal, buildable PoC that proves the agentic-booking loop works end-to-end:

1. **Phase 1: Provider Capability Provisioning** — [[Provider Capability Provisioning]]
   - Seller logs in via Supabase Auth, describes their service (text input for Core; docx/pdf/URL for Stretch)
   - [[Extraction Agent]] parses the description and infers structured fields (`category`, `service_type`, `attributes`)
   - [[Clarification Agent]] checks for missing fields and asks follow-up questions (max 2 rounds)
   - Result: a `provider_capabilities` row with `status = 'complete'` is persisted

2. **Phase 2: Agent-Mediated Service Matching** — [[Agent-Mediated Service Matching]]
   - Agent (stubbed: chat UI) sends a user's need + profile
   - [[Clarification Agent]] again checks if the need is specific enough (max 2 rounds)
   - If clear, Platform performs semantic matching via OpenAI embeddings (pgvector backend)
   - Returns ranked list of matching providers and their capabilities

3. **Phase 3: Booking & Fulfillment** — [[Booking and Fulfillment Flow]]
   - Agent confirms a pick
   - Platform creates a `bookings` row
   - Seller can see the booking in their auth-gated list

## Key Design Decisions

### Category-Agnostic Schema
The `provider_capabilities` table uses:
- `category` (text, not enum) — inferred by the Extraction Agent (e.g. `'hair_salon'`, `'health'`, `'real_estate'`)
- `attributes` (jsonb) — category-specific structured data (e.g. `{"duration_min": 120, "specialty": "balayage"}` for a salon)
- Both fields are folded into the embedding so semantic matching works across categories without category-specific code paths

This design ensures the Platform can support arbitrary service-provider domains without rewriting extraction prompts or schema.

### Clarification Loop Cap
Both [[Extraction Agent]] and [[Clarification Agent]] cap at **2 clarification rounds**:
- If still incomplete/ambiguous after round 2, Phase 1 falls back to "complete with best-effort field values" (marks `status: 'complete'` anyway)
- Phase 2 falls back to "return closest matches despite unresolved ambiguity"

This prevents infinite loops and forces the system to make decisions under uncertainty — a core tenet of [[happy-path-poc|happy-path PoCs]].

### Testing Strategy
- **Manual end-to-end:** one Seller, one Agent, one booking — run the UI flow start-to-finish (acceptance check per [[Success Criteria]] §8)
- **Minimal automation:** one NestJS e2e smoke test that orchestrates Core phases in sequence (text onboard → clarify → match → book). Mocks OpenAI to avoid API calls in CI.
- **No React component tests** for the PoC (manual UI verification only)

## Tech Stack

| Layer | Technology | Notes |
|-------|-----------|-------|
| **Frontend** | React 19 + TypeScript + Vite | Will add shadcn/ui + TanStack Query |
| **Backend** | NestJS 11 + TypeScript | Prettier configured (`singleQuote: true`, `trailingComma: all`) |
| **Database/Vector Store** | Supabase (Postgres + pgvector) | Local dev via Docker, Supabase CLI |
| **Auth** | Supabase Auth | Email/password for Sellers; Users stay anonymous |
| **AI** | OpenAI API | `gpt-4o-mini` (or similar cheap chat model) for agents; `text-embedding-3-small` for embeddings |
| **Document Parsing** | mammoth (.docx), pdf-parse (.pdf), fetch + HTML-to-text (URLs) | Server-side in NestJS |

## Project Structure (Monorepo)

```
Searchify/
├── db/supabase/
│   ├── migrations/
│   │   ├── 0001_module5_poc.sql      # providers, provider_capabilities, bookings
│   │   └── 0002_seed.sql              # one seeded Provider + capability (hair salon)
├── nestjs/src/
│   ├── providers/      # Phase 1: onboarding, ingestion, extraction + clarification
│   ├── match/          # Phase 2: semantic matching
│   ├── bookings/       # Phase 3: booking & fulfillment
│   └── ai/             # shared OpenAI client
├── react/src/
│   ├── pages/
│   │   ├── Login.tsx               # Supabase Auth
│   │   ├── SellerOnboarding.tsx    # Phase 1
│   │   ├── AgentMatch.tsx          # Phase 2
│   │   └── BookingConfirmation.tsx # Phase 3 + seller booking list
└── flutter/           # NOT TOUCHED
```

## API Surface

| Method | Path | Phase | Purpose |
|--------|------|-------|---------|
| POST   | `/providers/onboard` | 1 | Text/docx/pdf/URL → Extraction Agent → Clarification Agent → `provider_capabilities` (pending or complete) |
| POST   | `/providers/:id/capabilities/:capId/clarify` | 1 | Answer clarification question(s) → re-run Clarification Agent → persist when `status: complete` |
| POST   | `/match` | 2 | User need + profile → Clarification Agent (need specific enough?) → semantic search → ranked options |
| POST   | `/bookings` | 3 | Pick a matched option → create `bookings` row |
| GET    | `/providers/:id/bookings` | 3 | Seller's booking list (auth-gated) |

## Success Criteria (Core)

1. **Seller logs in** → submits text description → Extraction Agent fills fields → if Clarification Agent flags gaps, Seller answers → `provider_capabilities` row with `status = 'complete'` exists
2. **Agent/User submits need** → if too vague, Clarification Agent returns a question → User answers → matched provider returned
3. **Confirm booking** → `bookings` row created and visible in Seller's list

Success is measured by a manual run-through of all three phases in order. Seeded provider (hair salon) can be used as fallback if Phase 1 has issues.

## Stretch Goals (if time remains)

- Provider onboarding via .docx, .pdf, website URL
- Seed migration with one complete hair-salon Provider Capability (for Phase 2/3 testing fallback)

## Boundaries

**Always:**
- Keep work inside `react/`, `nestjs/`, `db/` of Searchify repo
- Use Supabase migrations for schema changes
- Load secrets from `.env` files (gitignored)

**Ask First:**
- Schema changes beyond the 3 tables
- New major dependencies

**Never:**
- Touch `flutter/`
- Commit secrets or `.env`
- Add Enterprise features (payments, RLS, multi-tenant)

## Open Questions (from SPEC §9)

- **Glossary:** PV / DV_M terms (from prior research) still unconfirmed; not currently blocking since schema uses plain English
- **OpenAI model choice:** defaulting to `gpt-4o-mini` for cost/latency; flag if a different model is preferred

## Related Notes

- [[Agentic Commerce]] — Module 5 framing within the GEO/AEO SaaS
- [[Provider Capability Provisioning]] — Phase 1 deep-dive
- [[Agent-Mediated Service Matching]] — Phase 2 deep-dive
- [[Booking and Fulfillment Flow]] — Phase 3 deep-dive
- [[Extraction Agent]] — NLP agent for parsing seller descriptions
- [[Clarification Agent]] — NLP agent for asking follow-up questions
- [[Semantic Matching via pgvector]] — how matching works
- [[Category-Agnostic Service Schema]] — design rationale for the jsonb `attributes` field
- [[happy-path-poc]] — testing and scope discipline for the PoC
- [[Service-Matching MVP Platform]] — product entity
