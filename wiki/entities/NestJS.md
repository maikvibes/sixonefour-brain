---
type: entity
entity_type: technology
created: 2026-06-13
updated: 2026-06-13
role: backend-framework
sources: .raw/searchify-module5-poc-specification-2026-06-13.md
tags: [nestjs, backend, framework, typescript, rest-api]
status: stub
---

# NestJS

**What it is:** Node.js backend framework used for the [[searchify-module5-poc-specification|Module 5 PoC API]].

## Role in Module 5

- **Version:** NestJS 11 + TypeScript (default scaffold)
- **Responsibilities:**
  - Exposes Phase 1, 2, 3 API endpoints (`/providers/onboard`, `/match`, `/bookings`, etc.)
  - Orchestrates [[Extraction Agent]] and [[Clarification Agent]] calls to OpenAI
  - Computes semantic embeddings via OpenAI embeddings API
  - Handles document ingestion (docx, pdf, URL parsing) via `mammoth`, `pdf-parse`, `fetch`
  - Connects to Supabase Postgres for provider/capability/booking persistence

## Code Organization

Per [[searchify-module5-poc-specification]] §4:

```
nestjs/src/
├── providers/      # Phase 1: onboarding, ingestion, extraction + clarification
├── match/          # Phase 2: semantic matching
├── bookings/       # Phase 3: booking & fulfillment
└── ai/             # shared OpenAI client (Extraction Agent, Clarification Agent, embeddings)
```

- **Module/Controller/Service pattern:** Follow standard NestJS conventions
- **Formatting:** Prettier with `singleQuote: true`, `trailingComma: "all"`, `endOfLine: "auto"` — run `npm run format` before committing
- **Linting:** ESLint flat config with `typescript-eslint.recommendedTypeChecked` + `eslint-plugin-prettier`
  - `no-explicit-any` is off
  - `no-floating-promises` and `no-unsafe-argument` are warnings only

## Related Notes

- [[searchify-module5-poc-specification]] — Module 5 PoC spec (§2 Tech Stack, §4 Project Structure, §5 Code Style)
- [[Service-Matching MVP Platform]] — the product this API serves
- [[Extraction Agent]] — NLP agent orchestrated by NestJS
- [[Clarification Agent]] — NLP agent orchestrated by NestJS
- [[Supabase]] — database/auth backend
- [[OpenAI]] — AI service for agents and embeddings
