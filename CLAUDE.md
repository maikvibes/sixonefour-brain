# SixOneFour Hackathon Vault: LLM Wiki

Mode: A (Personal / Research)
Purpose: Product research and architecture for an AI-powered personalization SaaS targeting the Vietnamese market.
Owner: maik
Created: 2026-06-13

## Architecture

Three layers:

```
vault/
├── .raw/        # Layer 1: immutable source documents
├── contexts/    # Layer 1b: research context (read-only for wiki ingest)
├── wiki/        # Layer 2: LLM-generated knowledge base
└── CLAUDE.md    # Layer 3: this file — schema and instructions
```

## Wiki Structure

```
wiki/
├── index.md          # master catalog of all pages (read first)
├── log.md            # append-only operation log (newest entries on top)
├── hot.md            # hot cache: ~500-word recent-context summary
├── overview.md       # executive summary of the whole wiki
├── sources/          # one summary page per ingested raw source
├── entities/         # people, products, platforms, systems
├── concepts/         # ideas, patterns, design decisions
└── synthesis/        # filed answers to user queries and cross-source synthesis
```

## Page Conventions

- All wiki pages use YAML frontmatter with at minimum: `type`, `title`, `created`, `updated`, `tags`, `status`.
- Every page gets a `wiki/*` tag (e.g. `wiki/source`, `wiki/entity`, `wiki/concept`, `wiki/synthesis`).
- Wikilinks use `[[Note Name]]` format — filenames are unique, no paths needed. Use them heavily for graph view.
- Source summaries use additional frontmatter: `sources` (link to .raw file), `source_type`, `key_claims` (array of factual claims).
- Entity pages use: `entity_type`, `role`, `sources`.
- Concept pages use: `sources`, `confidence` (high/medium/low).
- Confidence tracks how well-supported a claim is by ingested sources. `high` = multiple sources agree. `medium` = single source or research context. `low` = speculative/from one passing mention.
- `status` values: `stub` (placeholder) → `developing` (real content) → `mature` (comprehensive, well-linked) → `evergreen` (unlikely to need updates).
- `date_updated` / `updated` tracked in frontmatter.

## Operations

### Ingest

Drop a source in `.raw/` (or paste content), say "ingest [filename]". The ingest operation:

1. Read the raw source completely.
2. Create a source summary in `wiki/sources/` — factual, what the source says.
3. Create/update entity pages in `wiki/entities/`.
4. Create/update concept pages in `wiki/concepts/`.
5. Update `wiki/index.md` (add to tables, remove from unprocessed).
6. Update `wiki/overview.md` if the big picture changed.
7. Overwrite `wiki/hot.md` with updated recent context.
8. Append to `wiki/log.md` (newest entry at TOP).
9. Update `.raw/.manifest.json` with ingest record.

A single ingest typically touches 5-15 wiki pages.

### Query

Ask questions against the wiki:

1. Read `wiki/hot.md` first (recent context).
2. Read `wiki/index.md` to find relevant pages.
3. Read relevant wiki pages (not raw sources — the wiki should have what you need).
4. Synthesize an answer with wikilinks.
5. If the answer is substantial, file it as a new page in `wiki/synthesis/`.
6. Update index and log.

### Lint

Say "lint the wiki" — health check:
- Orphan pages (no inbound links from other wiki pages).
- Broken wikilinks.
- Stale pages (updated older than newest relevant source).
- Contradictions between pages.
- Concepts mentioned in prose but lacking their own page.
- Missing cross-references.
- Index completeness (all pages listed).

### Batch Ingest

Drop multiple files / say "ingest all of these" — processes each source, then does a cross-reference pass, then updates index/hot/log once at the end.

## Rules

- **Raw sources are IMMUTABLE** — `.raw/` files are never modified. Even if metadata is wrong, the wiki layer is where you add clarity.
- **Always update `wiki/index.md` and `wiki/log.md` on every wiki change.**
- **Keep source summaries factual** — what the source says. Interpretation, comparisons, and "what this means" go in `wiki/concepts/` or `wiki/synthesis/`.
- **When sources contradict each other, note it explicitly** — use `> [!contradiction]` callouts. Never silently overwrite a prior claim.
- **Use `[[wikilinks]]` heavily** for Obsidian graph view.
- **File query answers back into `wiki/synthesis/`** — this is how explorations compound in the knowledge base.

## Vault Context

This vault contains two kinds of content:

1. **`contexts/`** — research notes organized by topic (personalization, AI, search/recommendations, Vietnam, GEO/AEO, case studies, use cases). These are intermediate between raw and wiki — they represent synthesized research but aren't immutable. The wiki may reference them but should not modify them without asking.
2. **`templates/` and `examples/`** — a product design workflow (design thinking → persona → journey map → DVF → roadmap → PRD → prototype → pitch deck). The worked example is an LMS career-pathway tool for the Vietnamese market.
3. **`Searchify/`** — a separate NestJS + React/Vite project (not yet mapped in wiki).
4. **`sixonefour_hackathon/`** — hackathon deliverables.

## Search

This vault is indexed by qmd for hybrid BM25/vector search. After adding wiki pages, run:
```
qmd update && qmd embed
```

To search: `qmd query "your question"` or via MCP server (`qmd mcp`).
