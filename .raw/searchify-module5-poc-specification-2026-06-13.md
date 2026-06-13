# SPEC: Searchify — Module 5 PoC (Agentic Booking & Service Matching)

> Phase 1 of spec-driven-development. This describes the **single-session, happy-path PoC**
> for Module 5 of the GEO/AEO SaaS blueprint — see the vault at `C:\Vault\sixonefour\wiki\`
> (`overview.md`, `Agentic Commerce.md`, `Service-Matching MVP Platform.md`) for the full
> product framing. This SPEC covers only what's needed to demo the 3-phase loop end-to-end.

## 1. Objective

Prove that the **agentic-booking loop** works end-to-end in a real (if minimal) stack:

1. **Provider Capability Provisioning** — a Seller authenticates (Supabase Auth) and
   describes their service via free text, an uploaded `.docx`/`.pdf`, or a website URL. The
   Platform extracts raw text, runs it through an **Extraction Agent** to populate structured
   fields, then a **Clarification Agent** checks for missing/ambiguous fields and asks the
   Seller follow-up questions until the Provider Capability is complete.
2. **Agent-Mediated Service Matching** — an Agent (stubbed: a simple chat UI backed by an
   LLM) sends a user need + profile. The same **Clarification Agent** pattern applies on the
   user side: if the need is too vague to match well, the Platform returns a clarification
   question for the Agent to relay to the User. Once clear, the Platform semantically matches
   against stored Provider Capabilities and returns ranked options.
3. **Booking & Fulfillment** — the Agent confirms a pick; the Platform creates a booking
   record and the Seller can see it (auth-gated).

One Seller, one Agent/User, one booking. To keep this buildable in a single session, scope is
split into **Core** (must work for the demo) and **Stretch** (build if time remains) — see
§8 Success Criteria.

**Category-agnostic by design:** the Platform must support arbitrary service-provider
categories (e.g. hair salons, health/medical services, professional consultation, house
rental agents) without category-specific schema or code paths. A `category` field plus an
open `attributes jsonb` field carry whatever structured details the Extraction Agent finds
relevant for that category (e.g. `{"sqft": 850, "bedrooms": 2}` for a rental,
`{"specialty": "dermatology", "insurance": ["Aetna"]}` for a health provider,
`{"service": "balayage", "duration_min": 120}` for a salon). The demo only needs **one**
seeded category (see §8), but extraction prompts, schema, and matching must not assume a
fixed category.

## 2. Tech Stack

- **Frontend:** React 19 + TypeScript + Vite (`react/`). Add **shadcn/ui** for components and
  **TanStack Query** for data fetching (not yet installed).
- **Backend:** NestJS 11 + TypeScript (`nestjs/`), default scaffold.
- **Database/Infra:** Supabase — Postgres with **pgvector** for semantic matching, plus
  **Supabase Auth** for Seller accounts (`db/`, not yet initialized).
- **AI:** **OpenAI API** for everything — chat/completions for the Extraction Agent and
  Clarification Agent, and an embeddings model (e.g. `text-embedding-3-small`) for `/match`.
  Key supplied via `.env` as `OPENAI_API_KEY` (gitignored, user provides the value).
- **Document ingestion** (Stretch): `.docx` via `mammoth`, `.pdf` via `pdf-parse`, website URL
  via `fetch` + HTML-to-text extraction — all server-side in NestJS, producing raw text that
  feeds the same Extraction Agent as the plain-text path.
- **Out of scope entirely:** `flutter/` (mobile client).

## 3. Commands

```bash
# db/ — Supabase local stack (run first)
npx supabase init        # one-time
npx supabase start        # starts local Postgres + Auth + Studio (needs Docker)
npx supabase db reset     # (re)apply migrations + seed in db/supabase/migrations & seed.sql

# nestjs/ — API
npm install
# .env: OPENAI_API_KEY=..., SUPABASE_URL=..., SUPABASE_SERVICE_ROLE_KEY=...
npm run start:dev         # watch mode, http://localhost:3000

# react/ — UI
npm install
# .env: VITE_SUPABASE_URL=..., VITE_SUPABASE_ANON_KEY=...
npm run dev                # Vite dev server
npm run lint
```

## 4. Project Structure

Monorepo (`Searchify/`, already cloned):

```
Searchify/
├── db/             # Supabase workspace
│   └── supabase/migrations/
│       ├── 0001_module5_poc.sql   # providers, provider_capabilities, bookings
│       └── 0002_seed.sql           # one seeded Provider + complete Provider Capability
├── nestjs/         # API
│   └── src/
│       ├── providers/   # Phase 1: onboarding, ingestion, extraction + clarification
│       ├── match/       # Phase 2: agent-mediated semantic matching + clarification
│       ├── bookings/     # Phase 3: booking & fulfillment
│       └── ai/           # shared OpenAI client: Extraction Agent, Clarification Agent, embeddings
├── react/          # UI
│   └── src/
│       ├── pages/Login.tsx               # Supabase Auth (Seller)
│       ├── pages/SellerOnboarding.tsx    # Phase 1 (input method + clarification loop)
│       ├── pages/AgentMatch.tsx           # Phase 2 (chat + clarification loop)
│       └── pages/BookingConfirmation.tsx  # Phase 3 + seller booking list
└── flutter/        # NOT TOUCHED for this PoC
```

### Schema (`db/supabase/migrations/0001_module5_poc.sql`)
- `providers (id, auth_user_id FK -> auth.users, name, raw_description, source_type text, source_ref text, created_at)`
  - `source_type`: `'text' | 'docx' | 'pdf' | 'url'`
- `provider_capabilities (id, provider_id FK, category text, service_type text, description text, location text, price text, time_slots jsonb, additional_info text, attributes jsonb, embedding vector, status text, created_at)`
  - `category`: open text, e.g. `'hair_salon' | 'health' | 'consultation' | 'real_estate' | ...` — not an enum, the Extraction Agent infers it.
  - `attributes`: category-specific structured extras the Extraction Agent finds (see §1 examples). Folded into the text used for `embedding` so semantic matching works across categories.
  - `status`: `'pending_clarification' | 'complete'`
- `bookings (id, provider_id FK, capability_id FK, user_name text, need_description text, status text, created_at)`

**Auth scope:** Sellers authenticate via Supabase Auth (email/password) to create/own a
`providers` row and view their bookings. The User/Agent side of the demo stays anonymous —
`bookings.user_name` is free text, no `auth.users` link. (If a real end-user account is
needed later, that's a follow-up, not part of this PoC.)

### NestJS API surface
| Method | Path | Phase | Purpose |
|---|---|---|---|
| POST | `/providers/onboard` | 1 (Core: text; Stretch: docx/pdf/url) | Accepts `{ sourceType: 'text'|'docx'|'pdf'|'url', content }` (text/url) or multipart file (docx/pdf). Extracts raw text → Extraction Agent infers `category`, `service_type`, and category-specific `attributes` → Clarification Agent checks completeness. Returns either `{ status: 'pending_clarification', questions: [...] }` or `{ status: 'complete', capability }`. Requires Seller auth. |
| POST | `/providers/:id/capabilities/:capId/clarify` | 1 | Seller answers clarification question(s); re-runs Clarification Agent; persists when status becomes `complete`. Requires Seller auth. |
| POST | `/match` | 2 | Agent sends `{ userProfile, need }`. Clarification Agent checks if `need` is specific enough; returns `{ status: 'needs_clarification', question }` or `{ status: 'matched', options: [...] }` (semantic search over `provider_capabilities`). |
| POST | `/bookings` | 3 | Agent confirms a pick (`{ providerId, capabilityId, userName, needDescription }`); creates a `bookings` row. |
| GET | `/providers/:id/bookings` | 3 | Seller-side list of bookings. Requires Seller auth. |

**Clarification loop cap (confirmed):** both `/providers/onboard` → `/clarify` and `/match`
cap at **2 clarification rounds**. If still incomplete/ambiguous after round 2, the
Clarification Agent falls back to "complete with what we have" (Phase 1, marks
`status: 'complete'` using best-effort field values) or "best-effort match" (Phase 2,
returns the closest matches despite the unresolved ambiguity) rather than looping further.

### React UI surface
- **Login** — Supabase Auth email/password for Sellers (use `@supabase/auth-ui-react` or a
  minimal custom form).
- **SellerOnboarding** — Core: textarea for free-text description. Stretch: add
  docx/pdf upload + URL input, routed to the same `/providers/onboard` endpoint. After
  submit, render any clarification questions and loop until `status: 'complete'`.
- **AgentMatch** — chat-style input for the user's need + minimal profile fields. If the
  response is `needs_clarification`, show the question and let the user answer (loop);
  otherwise show ranked matched option(s).
- **BookingConfirmation** — pick a matched option → confirm → show booking confirmation;
  plus a simple authenticated list of bookings for the logged-in Seller.

## 5. Code Style

- **react/**: ESLint flat config (`@eslint/js` + `typescript-eslint` recommended +
  `eslint-plugin-react-hooks` + `eslint-plugin-react-refresh`). No Prettier configured —
  don't add one for this PoC. TS is *not* in full `strict` mode but has
  `noUnusedLocals`/`noUnusedParameters`/`noFallthroughCasesInSwitch`; respect those.
- **nestjs/**: Prettier (`singleQuote: true`, `trailingComma: "all"`, `endOfLine: "auto"`) —
  run `npm run format` before committing. ESLint flat config with
  `typescript-eslint.recommendedTypeChecked` + `eslint-plugin-prettier`; `no-explicit-any`
  is off and `no-floating-promises`/`no-unsafe-argument` are warnings only. CommonJS module
  output, decorators enabled (standard Nest module/controller/service pattern).
- Follow existing module conventions (`*.module.ts`, `*.controller.ts`, `*.service.ts`) for
  each of `providers/`, `match/`, `bookings/`, `ai/`.

## 6. Testing Strategy

Single-session happy-path PoC — minimal testing only:
- One NestJS e2e smoke test (`test/app.e2e-spec.ts`-style) that runs the **Core** loop in
  sequence: onboard provider via text → answer clarification (if any) → match → book,
  asserting 2xx responses and the booking row exists. Mock the OpenAI client in this test
  (no real API calls in CI).
- No React component tests for this PoC.
- Manual end-to-end run-through via the UI is the primary acceptance check (see §8).

## 7. Boundaries

**Always**
- Keep all work inside `react/`, `nestjs/`, `db/` of the `Searchify/` repo.
- Use Supabase migrations under `db/supabase/migrations/` for schema changes — don't hand-edit the DB.
- Follow each subproject's existing lint/format config (run `npm run lint` / `npm run format`).
- Load secrets (`OPENAI_API_KEY`, Supabase keys) from `.env` files that are gitignored — never hardcode.

**Ask First**
- Adding document-parsing dependencies beyond `mammoth` (docx) and `pdf-parse` (pdf).
- Any schema change beyond the 3 tables above.
- Installing new major dependencies beyond shadcn/ui, TanStack Query, mammoth, pdf-parse.
- Extending auth to the User/Agent side (currently anonymous by design).

**Never**
- Touch `flutter/`.
- Commit secrets, API keys, or `.env` files.
- Add payments, RLS-based multi-tenant policies, or other "Enterprise Readiness" features
  (see `geo_saas_blueprint.md`) — explicitly deferred past this PoC.
- Rewrite git history on the cloned repo.

## 8. Success Criteria

**Core (must work for the demo)** — a manual run-through, in order, succeeds using
**text-only** onboarding and the seeded provider as a fallback:
1. Seller logs in (Supabase Auth) and submits a free-text service description via
   **SellerOnboarding** → Extraction Agent fills fields → if Clarification Agent flags
   anything missing, the Seller answers → a `provider_capabilities` row with
   `status = 'complete'` exists.
2. Via **AgentMatch**, submit a need → if too vague, receive and answer a clarification
   question → the matched provider/capability is returned.
3. Confirm the booking via **BookingConfirmation** → a `bookings` row is created and visible
   in the logged-in Seller's booking list.

**Stretch (if time allows)**
- Provider onboarding also works via `.docx` upload, `.pdf` upload, and a website URL
  (crawled + parsed → same Extraction Agent pipeline).
- Seed migration (`0002_seed.sql`) provides one ready-made Provider + complete capability so
  Phase 2/3 can be demoed even if Phase 1's live flow has issues. Use a **hair salon** as the
  seeded category — concrete and easy to demo (e.g. service_type "Balayage", location,
  price, time_slots, attributes like `{"duration_min": 120}`) — but the schema/prompts must
  remain category-agnostic (see §1).

All Core phases run against the local Supabase Postgres instance (with real Auth), the
NestJS API, and the React dev server — no mocked backend in the manual demo.

## 9. Open Questions

- **PV / DV_M glossary** (from `.raw/mvp-service-matching-architecture-2026-06-13.md`) —
  still unconfirmed; not currently blocking since the schema above uses plain English names.
- **OpenAI model choice** — defaulting to a small/cheap chat model (e.g. `gpt-4o-mini`) for
  both agents and `text-embedding-3-small` for embeddings, to keep latency/cost low during
  the demo. Flag if a different model is preferred.
