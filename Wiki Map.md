---
type: moc
---

# Wiki Map

Navigation hub for the hackathon vault. The project is an AI-powered personalization product for the Vietnamese market — the worked example throughout `examples/` is **an LMS career-pathway tool for anxious teens** ("Anxious Alex").

## Product Design Workflow (Template ↔ Example)

Each numbered template has a matching filled-in example built around the LMS career-pathway concept.

| # | Template | Example |
|---|----------|---------|
| 01 | [[01_design_thinking_doc]] | [[01_design_thinking_doc_example]] |
| 02 | [[02_persona]] | [[02_persona_example]] — "Anxious Alex" |
| 03 | [[03_journey_map]] | [[03_journey_map_example]] |
| 04 | [[04_dvf]] | [[04_dvf_example]] |
| 05 | [[05_product_roadmap]] | [[05_product_roadmap_example]] |
| 06 | [[06_prd]] | [[06_prd_example]] |
| 07 | [[07_prototype]] | [[07_prototype_example]] |
| 08 | [[08_pitch_deck]] | [[08_pitch_deck_example]] |

Methodology: [[artifact_overview_and_usage]] · [[artifact_boundaries]] · [[best_and_worst_practices]]

## Research Context

### Personalization
- [[what_is_personalization]] — personalization vs. customization, defines the core terms
- [[aspects_of_personalization]] — taxonomy: contextual, behavioral, lifecycle, omnichannel
- [[personalization_research]] — ROI stats and the privacy "trust gap"
- [[roi_and_user_impact]] — ROI/revenue/CLV figures, pain points addressed
- [[user_research_and_trends]] — why users expect personalization (zero-party data, anticipatory design)
- [[product_design_implications]] — modular UI, cold start, transparency, new metrics

### AI in Practice
- [[ai_enabled_personalization]] — AI techniques (embeddings, bandits, LLMs) powering personalization
- [[new_ai_possibilities]] — multi-modal AI, synthetic data, tutoring, no-code
- [[recent_product_developments]] — Zero-UI, generative UI, micro-personalization
- [[ai_assisted_development]] — AI-assisted SDLC, IDE copilots, agents
- [[dora_report_insights]] — DORA 2024/2025 findings on AI dev productivity/risk
- [[stanford_ai_index_insights]] — global AI adoption/industry shift data
- [[practical_ai_recommendations]] — HITL, cold start, XAI, KPI recommendations
- [[workshop_prompts]] — privacy, cold start, data silos, filter bubble prompts

### Search & Recommendations
- [[overview]] — search/recommendation as the primary product interface
- [[history_of_search_engines]] — indexing → AI answer engines
- [[history_of_recommendations]] — collaborative filtering → deep learning
- [[history_of_interfaces]] — CLI → GUI → touch → conversational AI

### Case Studies
- [[case_study_amazon]] — item-to-item collaborative filtering
- [[case_study_netflix]] — personalized artwork via multi-armed bandits
- [[case_study_spotify]] — Discover Weekly hybrid recommendation model
- [[case_study_squirrel_ai]] — AI adaptive learning / knowledge graphs in education
- [[case_study_lifesg]] — Singapore govt proactive personalization ("Moments of Life")

### Use Cases
- [[education]] — AI personalization in adaptive learning
- [[finance]] — AI personalization in home loans/banking
- [[investment]] — AI robo-advisory thematic investing
- [[job_search]] — semantic matching for recruitment
- [[marketing]] — hyper-personalization marketing case studies

### User Behaviors & Analytics
- [[user_personas]] — behavioral personas for AI personalization design
- [[trend_context_awareness]] — context-aware UX, sensors, dynamic UI
- [[trend_instant_gratification]] — on-demand UX, time-to-value
- [[trend_short_attention_spans]] — "TikTok effect," algorithmic feeds

### Vietnam Context
- [[demographics_and_population]] — population data, Gen Z/Millennial digital profiles
- [[challenges_by_population_subset]] — generational pain points (Gen Z, Millennials, elderly)
- [[challenges_for_the_country]] — middle-income trap, digital divide
- [[it_industry_boom]] — IT outsourcing growth and value-chain shift
- [[it_workforce]] — IT talent shortage and skills mismatch
- [[startup_ecosystem]] — funding, sectors, ecosystem maturation
- [[tech_trends]] — AI adoption and digital transformation 2024-2025

### GEO/AEO Product Research
A second product concept: an AI-search-visibility SaaS for the Vietnamese market. See [[contexts/geo_aeo_research/README|GEO AEO Product Research README]] for the source and full citation list.
- [[geo_aeo_fundamentals]] — SEO vs. AEO vs. GEO, citation selection vs. absorption
- [[sme_vs_enterprise_segments]] — market segmentation: SME vs. Enterprise needs
- [[geo_technical_frameworks]] — GEO-SFE, AgenticGEO/MAGEO, llms.txt, bot governance, schema
- [[vietnam_geo_localization]] — code-switching, dual-language strategy, Vietnamese NLP maturity
- [[geo_saas_blueprint]] — 4-module SaaS architecture and enterprise readiness

### MVP Architecture (Agentic Commerce)
A `wiki/` knowledge base documenting the MVP system architecture from a sequence diagram the user identified as this product's architecture. See [[overview|Wiki Overview]] and [[index|Wiki Index]]. Carries an open `[!gap]` on how it relates to the [[geo_saas_blueprint|4-module GEO/AEO blueprint]] above.
- [[mvp-service-matching-architecture]] — source sequence diagram (3 phases)
- [[Service-Matching MVP Platform]] — the Platform/DB entity
- [[Provider Capability Provisioning]] — Phase 1: Seller onboarding via NLP + clarification
- [[Agent-Mediated Service Matching]] — Phase 2: Agent ↔ Platform semantic matching
- [[Booking and Fulfillment Flow]] — Phase 3: booking, transaction logging, notification
- [[Agentic Commerce]] — synthesis concept + open product-direction question
