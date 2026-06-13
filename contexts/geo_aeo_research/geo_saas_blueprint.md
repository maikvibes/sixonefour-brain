# Context: SaaS Product Blueprint for AEO/GEO (5-Module Architecture)

> [!key-insight] Module 5 added — Agentic Booking (MVP/PoC)
> On 2026-06-13 the user confirmed that the sequence diagram in [[mvp-service-matching-architecture]] (Seller Onboarding → Agent-Mediated Service Matching → Booking & Fulfillment) is a **pivot/extension of this blueprint**, not a separate product: **Module 5, "Agentic Booking & Service Matching"** (below). It is scoped as a **simple proof-of-concept MVP** — the goal is to prove the agentic-booking loop can work in production, not to deliver the full Enterprise Readiness bar yet. See [[Agentic Commerce]] for the framing (GEO/AEO = being *cited*; Module 5 = being *booked*, by an AI agent acting for an end user).

**Problem Statement:** The complexity of generative-search behavior and the divergent needs of SME vs. Enterprise customers require a modular architecture — letting SMEs adopt affordably while meeting Enterprise compliance and scale requirements. This blueprint synthesizes the strengths and gaps of current AI-visibility platforms (Scrunch, Profound, xSeek, SE Visible, Otterly).

## Module 1: AI Visibility & Share-of-Voice Tracker
*   Ingests and classifies prompts by persona/funnel stage; auto-retrieves answers from LLMs (ChatGPT, Claude, Gemini, Perplexity).
*   Quantifies brand presence, citation rate, and sentiment analysis within AI-generated answers.
*   Differentiator: goes beyond raw data (like Otterly/Peec AI) by converting findings into action (like Goodie AI).

## Module 2: AI Crawler & Access Analytics
*   Integrates server-log or CDN edge analytics (e.g., Cloudflare); filters AI bot traffic (GPTBot, OAI-SearchBot) via JA3 fingerprints.
*   Detects WAF misconfigurations that accidentally block AI bots; identifies "crawl gaps" on high-converting pages.
*   Differentiator: avoids costly manual log analysis; offers a specialized, visual interface (like xSeek) instead of generic dashboards.

## Module 3: GEO-SFE Content Auditor & Compiler
*   Applies NLP scoring per the [[geo_technical_frameworks|GEO-SFE framework]]; auto-generates and validates `llms.txt`/`llms-full.txt`; configures JSON-LD schema tags.
*   Flags Meso-structure failures (Island Test) and Macro-structure failures (Answer-First); recommends chunking, table insertion, and statistical citations.
*   Differentiator: avoids producing unnatural "AI slop" (a risk with pure-generation tools like Surfer AI/Writesonic) by acting as a structural *guide* rather than a content generator.

## Module 4: Entity & Citation Intelligence
*   Reverse-engineers the third-party URLs most frequently cited by LLMs for industry queries.
*   Identifies the "Earned Media" strategy behind competitor citations — answers *why* a competitor gets cited (displacement check), informing Digital PR targeting.
*   Differentiator: broader than on-page-only tools (like Profound) but action-focused for SMEs; supports targeting locally-authoritative platforms (see [[vietnam_geo_localization]]).

## Module 5: Agentic Booking & Service Matching (MVP / Proof-of-Concept)
*   **Provider Capability Provisioning** — Sellers describe their offering via NLP; the Platform runs a clarification loop and persists structured "Provider Capabilities" to the DB. See [[Provider Capability Provisioning]].
*   **Agent-Mediated Service Matching** — an AI Agent acting for an End User sends a User Profile + need to the Platform, which semantically matches against Provider Capabilities and returns clarified options for the Agent to present. See [[Agent-Mediated Service Matching]].
*   **Booking & Fulfillment** — the Agent confirms a pick, the Platform commits the order and notifies the Seller. See [[Booking and Fulfillment Flow]].
*   Differentiator / framing: where Modules 1–4 optimize for a brand being *cited* by an AI answer engine, Module 5 optimizes for a service provider being *selected and booked* by an AI agent acting on a user's behalf — see [[Agentic Commerce]]. Scoped deliberately small (PoC) to validate the end-to-end loop before Enterprise-grade hardening.
*   Architecture detail and open implementation questions: [[Service-Matching MVP Platform]], [[mvp-service-matching-architecture]].

## Enterprise Readiness
The full platform must be built on privacy-by-design (SOC 2 Type II), SSO, granular RBAC for multi-brand agencies, and an open RESTful API for exporting AI-visibility data to internal data warehouses.

## Conclusion: Why This Matters
The shift from traditional search to generative engines is irreversible and redefines brand visibility entirely. GEO and AEO aren't merely SEO upgrades — they represent a new governance mindset combining **Structural Data Engineering** with **multi-channel Entity Reputation Management**. A product that addresses both Citation Selection (earned-media and crawler optimization) and Citation Absorption (llms.txt standardization plus GEO-SFE restructuring) — while serving SME flexibility needs and Enterprise compliance demands, with deep native-language (Vietnamese) NLP — creates durable strategic value, not just surface-level measurement.

## References & Further Reading
*   Best AI Visibility Tools for GEO (2026) — That Marketing Buddy
*   27 Best AI Search Visibility Tools for GEO (2026) — TMB
*   Best Generative Engine Optimization Tools for Mid-Sized B2B SaaS/Cybersecurity SaaS Companies — Reddit r/b2bmarketing
*   11 AI Tools for SEO and AEO (Prices, Features, Reviews, Etc.) — Leaps

**Keywords for Further Research:** AI Visibility Tracker, crawler analytics, GEO-SFE auditor, entity & citation intelligence, displacement check, SOC 2 Type II, RBAC.

## Related Notes
- [[geo_aeo_fundamentals]] — citation selection/absorption framework this blueprint operationalizes
- [[geo_technical_frameworks]] — technical detail behind Module 3 (GEO-SFE, llms.txt, bot governance)
- [[sme_vs_enterprise_segments]] — market segments this 4-module architecture serves
- [[vietnam_geo_localization]] — localization layer for this product in the Vietnam market
- [[artifact_overview_and_usage]] — product-artifact methodology for scoping this SaaS
- [[06_prd]] — PRD template applicable to specifying this product
- [[product_design_implications]] — UI/UX implications relevant to designing this tool's dashboards
- [[mvp-service-matching-architecture]] — MVP sequence diagram that defines Module 5
- [[Agentic Commerce]] — synthesis page framing Module 5 (agentic booking) as the transactional counterpart to GEO/AEO citation
