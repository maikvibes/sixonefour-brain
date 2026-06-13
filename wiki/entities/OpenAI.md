---
type: entity
entity_type: technology
created: 2026-06-13
updated: 2026-06-13
role: ai-platform
sources: .raw/searchify-module5-poc-specification-2026-06-13.md
tags: [openai, ai, llm, embeddings, api]
status: stub
---

# OpenAI

**What it is:** AI platform providing chat/completion models and embeddings API used throughout the [[searchify-module5-poc-specification|Module 5 PoC]].

## Role in Module 5

### Chat Model (for Agents)
- **Model choice:** `gpt-4o-mini` (or similar cheap chat model) for cost/latency optimization
- **Used by:**
  - [[Extraction Agent]] — parses seller free-text descriptions into structured fields
  - [[Clarification Agent]] — asks follow-up questions when extraction is incomplete

### Embeddings Model
- **Model:** `text-embedding-3-small`
- **Used by:** [[Semantic Matching via pgvector]] — converts service descriptions and user needs into vectors stored in Supabase pgvector for cosine-similarity matching

## API Access

- **Key:** `OPENAI_API_KEY` environment variable (`.env`, gitignored)
- **Usage:** Shared OpenAI client in `nestjs/src/ai/` orchestrated by `/providers/onboard` and `/match` endpoints

## Notes

- **Cost:** `gpt-4o-mini` and `text-embedding-3-small` are among the cheapest/fastest OpenAI models, suitable for demo/PoC usage
- **Alternatives:** Open question in [[searchify-module5-poc-specification]] §9 — if a different model is preferred, can be swapped easily since the client is centralized in the `ai/` module

## Related Notes

- [[searchify-module5-poc-specification]] — Module 5 PoC spec (§2 Tech Stack, §9 Open Questions)
- [[Extraction Agent]] — NLP agent powered by OpenAI chat
- [[Clarification Agent]] — NLP agent powered by OpenAI chat
- [[Semantic Matching via pgvector]] — embeddings from OpenAI
- [[Service-Matching MVP Platform]] — the product using these AI services
- [[NestJS]] — backend that calls OpenAI API
