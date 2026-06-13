---
type: entity
entity_type: technology
created: 2026-06-13
updated: 2026-06-13
role: frontend-framework
sources: .raw/searchify-module5-poc-specification-2026-06-13.md
tags: [react, frontend, ui, framework, typescript, vite]
status: stub
---

# React

**What it is:** Frontend framework used for the [[searchify-module5-poc-specification|Module 5 PoC UI]].

## Role in Module 5

- **Version:** React 19 + TypeScript
- **Build tool:** [[Vite]] (dev server with hot reload)
- **Component library:** [[shadcn/ui]] (to be installed)
- **Data fetching:** [[TanStack Query]] (to be installed)
- **Responsibilities:**
  - **Login** page — Supabase Auth (email/password for Sellers)
  - **SellerOnboarding** page — textarea for free-text description (Core); docx/pdf/URL inputs (Stretch)
  - **AgentMatch** page — chat-style interface for user needs + clarification loop
  - **BookingConfirmation** page — booking confirmation UI + seller's booking list

## Code Organization

Per [[searchify-module5-poc-specification]] §4:

```
react/src/
├── pages/
│   ├── Login.tsx               # Supabase Auth
│   ├── SellerOnboarding.tsx    # Phase 1
│   ├── AgentMatch.tsx          # Phase 2
│   └── BookingConfirmation.tsx # Phase 3 + seller booking list
└── ...
```

## Code Style

- **ESLint:** Flat config with `@eslint/js` + `typescript-eslint` recommended + `eslint-plugin-react-hooks` + `eslint-plugin-react-refresh`
- **No Prettier** configured for the PoC (don't add one)
- **TypeScript:** Not in full `strict` mode, but enforces `noUnusedLocals`, `noUnusedParameters`, `noFallthroughCasesInSwitch`
- **Linting:** Run `npm run lint` before committing

## Related Notes

- [[searchify-module5-poc-specification]] — Module 5 PoC spec (§2 Tech Stack, §4 Project Structure, §5 Code Style)
- [[Service-Matching MVP Platform]] — the product this UI serves
- [[Vite]] — build tool
- [[shadcn/ui]] — component library (to be added)
- [[TanStack Query]] — data fetching library (to be added)
- [[Supabase]] — auth backend
