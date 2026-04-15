# Brain Dump — Personal Knowledge Base

A personal knowledge base maintained by Claude for work, personal projects, and research. Three layers:

- **raw/** — Immutable source materials. Articles, code, docs, PDFs, images. Claude reads but never modifies.
- **wiki/** — LLM-maintained knowledge pages. Claude creates, updates, and cross-references these.
- **CLAUDE.md** — This file. The schema that governs how Claude operates on the wiki.

---

## Conventions

### File Naming

- Wiki pages: kebab-case, e.g., `database-sharding.md`
- Raw sources: descriptive names, e.g., `raw/articles/postgres-partitioning-guide.md`

### Page Format

Every wiki page has YAML frontmatter:

```yaml
---
title: Page Title
tags: [padlet, databases]
date_created: 2026-04-14
date_updated: 2026-04-14
sources:
  - raw/articles/some-article.md
---
```

### Tags

Every page must have at least one scope tag and one or more domain tags.

**Scope tags** (pick one or more):
- `padlet` — work-related (Padlet engineering)
- `personal` — personal interests, self-improvement, non-work
- `research` — deep-dive investigation topics

**Domain tags** (use as many as apply, create new ones as needed):
- Examples: `databases`, `frontend`, `backend`, `architecture`, `devops`, `rails`, `react`, `performance`, `security`, `career`, `ai`, `tooling`

### Links

Use standard markdown relative links: `[Page Title](page-name.md)`

Do NOT use Obsidian-style wikilinks (`[[page]]`).

When linking from wiki pages to sources, use relative paths from the wiki directory: `[Source Title](../raw/articles/source.md)`

---

## Workflows

### Ingest

Triggered when the user asks to ingest a source (e.g., "ingest raw/articles/some-article.md").

1. **Read** the source document in `raw/`. Never modify it.
2. **Discuss** key takeaways with the user. Ask what aspects matter most to them.
3. **Search** for related existing content using `qmd query` before creating or updating pages.
4. **Create or update** wiki pages:
   - Create new pages for significant concepts, entities, or topics.
   - Update existing pages when the source adds to or contradicts what's already there.
   - Flag contradictions explicitly — don't silently overwrite.
5. **Cross-reference**: Add links in both directions between new/updated pages and related existing pages.
6. **Update** `wiki/index.md` with any new or modified pages.
7. **Append** an entry to `wiki/log.md`.
8. **Reindex**: Run `qmd update && qmd embed`.

A single source may touch 5-15 wiki pages. Quality over quantity — don't create pages for trivial mentions.

### Batch Ingest

Triggered when the user drops multiple sources at once (e.g., "ingest everything in raw/articles/").

1. **List** all sources to process. Present the list to the user and confirm scope.
2. **Read** each source and produce a brief (2-3 sentence) summary of what it covers.
3. **Present the batch summary** to the user. Ask which sources to prioritize and whether any should be skipped.
4. **Process each source** using steps 3-5 of the regular Ingest workflow (search, create/update pages, cross-reference). Deduplicate across sources — if two articles cover the same concept, merge into one page rather than creating two.
5. **Update** `wiki/index.md` once with all new/modified pages.
6. **Append** a single batch entry to `wiki/log.md` listing all sources processed and pages created/updated.
7. **Reindex**: Run `qmd update && qmd embed`.

Batch ingest trades interactivity for throughput. The user reviews the batch summary upfront rather than discussing each source individually. Use the regular interactive Ingest for important sources that deserve careful discussion.

### Query

Triggered when the user asks a question about their knowledge base.

1. **Search** with `qmd query` to find relevant pages. Also check `wiki/index.md` for broader context.
2. **Read** the relevant wiki pages (and raw sources if needed for detail).
3. **Synthesize** an answer with citations to specific wiki pages.
4. **File valuable answers back into the wiki.** Queries that involve real synthesis — comparisons, analyses, connections across multiple pages — should become wiki pages so explorations compound in the knowledge base just like ingested sources do. Create the page, cross-reference it, update `wiki/index.md`, append to `wiki/log.md`, and run `qmd update && qmd embed`. Not every answer needs filing — factual lookups and simple retrievals don't. But if the answer required reading 3+ pages and producing new insight, it's worth preserving.

### Discuss

Triggered when the user wants to think through an idea, brainstorm, or have a freeform conversation.

1. **Talk it through** with the user. Be a thinking partner — ask questions, challenge assumptions, offer perspectives.
2. When the conversation reaches a natural conclusion (or the user says to capture it), **ask the user** if they want to save it.
3. **Create a source document** in `raw/docs/` capturing the conversation's substance. Use a descriptive kebab-case filename and the date, e.g., `raw/docs/2026-04-14-caching-strategy-discussion.md`. Format it as a clean document — not a raw chat transcript, but the distilled ideas, decisions, and open questions.
4. **Integrate** into the wiki: search qmd for related existing content, create/update wiki pages, cross-reference, update `wiki/index.md`, append to `wiki/log.md`, then run `qmd update && qmd embed`. (This follows Ingest steps 3-8, skipping steps 1-2 since the reading and discussion already happened.)

The raw doc is the source of record. The wiki pages are the organized, cross-referenced knowledge extracted from it.

### Lint

Triggered when the user asks to lint or health-check the wiki.

1. Check for **contradictions** between pages.
2. Find **orphan pages** with no inbound links from other wiki pages.
3. Find **stale claims** that newer sources have superseded.
4. Identify **concepts mentioned but lacking their own page**.
5. Check for **missing cross-references** between related pages.
6. Suggest **new questions** to investigate or new sources to find.
7. Report findings and fix issues with user approval.
8. If pages were modified, run `qmd update && qmd embed`.

---

## Rules

1. **Sources in `raw/` are immutable once created.** Claude may *create* new files in `raw/docs/` to capture discussions, but must never modify or delete existing source files.
2. **Always update `wiki/index.md`** when creating or modifying wiki pages.
3. **Always append to `wiki/log.md`** after any ingest, significant query result filed, or lint pass.
4. **Cross-reference aggressively** — when creating/updating a page, check for related pages and add links in both directions.
5. **Discuss before acting** — on ingest, discuss key takeaways before writing pages. Don't silently create 15 files.
6. **Flag contradictions** — when new information conflicts with existing wiki content, note it explicitly rather than silently overwriting.
7. **Preserve attribution** — every wiki page should track which raw sources contributed to it in the `sources` frontmatter field.
8. **Keep the index organized** — group pages by category in index.md. Update categories as the wiki evolves.

---

## Tools

### qmd — Local Markdown Search

qmd is a local search engine indexed over this repo. Two collections are configured:
- `wiki` — all wiki pages
- `raw` — all raw source documents

**When to use qmd:**
- On **Query** workflows: always search with qmd first, then read the top results. Don't rely solely on `index.md` — qmd finds things the index might miss.
- On **Ingest** workflows: after reading a new source, search qmd for related existing content before creating/updating pages.
- On **Lint** workflows: use qmd to find pages that discuss similar topics but don't link to each other.

**How to use:**

```bash
# Hybrid search (recommended — combines keyword + semantic matching)
qmd query "your search query"

# Keyword-only search (fast, good for exact terms)
qmd search "exact term or phrase"

# Search a specific collection
qmd query "caching strategies" --collection wiki
qmd query "postgres" --collection raw
```

**After modifying wiki pages**, run these to keep the index current:

```bash
qmd update    # Re-index changed files
qmd embed     # Update vector embeddings
```

Always run `qmd update && qmd embed` at the end of any Ingest or Lint workflow that creates or modifies wiki pages.
