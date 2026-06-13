---
type: entity
entity_type: technology
created: 2026-06-13
updated: 2026-06-13
role: database-auth-platform
sources: .raw/searchify-module5-poc-specification-2026-06-13.md
tags: [supabase, postgres, database, vector-search, auth]
status: stub
---

# Supabase

**What it is:** Backend-as-a-service platform providing Postgres database, vector search, and authentication for the [[searchify-module5-poc-specification|Module 5 PoC]].

## Role in Module 5

- **Database:** Postgres with **pgvector** extension for semantic matching (embeddings)
- **Auth:** Supabase Auth (email/password for Sellers; Users stay anonymous)
- **Schema:** Three tables per [[searchify-module5-poc-specification]] §4:
  - `providers` — seller account + raw input metadata
  - `provider_capabilities` — structured service offerings (category, attributes, embedding)
  - `bookings` — transaction records
- **Local Dev:** Docker-based local stack via Supabase CLI

## Key Features Used

- **pgvector:** Enables semantic/cosine-similarity matching of service capabilities against user needs
- **Supabase Auth:** Seller login flow; user/agent side stays anonymous for the PoC
- **SQL migrations:** Schema changes via `db/supabase/migrations/` (never hand-edit the DB)

## Commands (Dev)

```bash
cd db/
npx supabase init        # one-time setup
npx supabase start       # local Postgres + Auth + Studio
npx supabase db reset    # (re)apply migrations + seed
```

## Related Notes

- [[searchify-module5-poc-specification]] — Module 5 PoC spec (§2 Tech Stack, §3 Commands)
- [[Semantic Matching via pgvector]] — how embeddings and vector matching work
- [[Service-Matching MVP Platform]] — the product using this database
- [[NestJS]] — backend that connects to Supabase
