# Wiki Schema & Operating Manual

This vault is an **LLM-maintained wiki**. A human curates sources and asks questions; the LLM (you) does all the reading, summarizing, cross-referencing, filing, and bookkeeping. The wiki is a *persistent, compounding artifact* — knowledge is compiled once when a source is ingested and then kept current, never re-derived from scratch on every query.

**Read this file at the start of every session before doing wiki work.**

---

## The three layers

1. **`raw/`** — Source documents. Articles, papers, PDFs, notes, images. **Immutable.** You read from here; you NEVER edit or delete anything in `raw/`. This is the source of truth.
2. **`wiki/`** — LLM-generated markdown pages. You own this layer entirely: create, update, cross-link, keep consistent.
3. **`CLAUDE.md`** (this file) — The schema. Conventions + workflows. Co-evolved over time. When we discover a better convention, update this file.

---

## Directory layout

```
index.md              catalog of every page (content-oriented) — READ FIRST on queries  [PROJECT ROOT]
log.md                append-only chronological record (parseable)                       [PROJECT ROOT]
overview.md           the evolving synthesis / thesis — the front door                   [PROJECT ROOT]
CLAUDE.md             this schema                                                        [PROJECT ROOT]
raw/                  source documents (immutable)
  assets/             downloaded images / attachments
wiki/
  sources/            one page per ingested source
  entities/           people, orgs, products, places — the nouns
  concepts/           ideas, themes, mechanisms, debates — the abstractions
  notes/              query results worth keeping (analyses, comparisons)
```

`index.md`, `log.md`, and `overview.md` live at the **project root** (not inside `wiki/`); the page directories live under `wiki/`. Create category folders lazily — only when the first page of that type exists. Don't pre-create empty dirs.

---

## Page conventions

### Wikilinks
Use Obsidian wikilinks: `[[entities/Some Entity]]` or, when the basename is unique, `[[Some Entity]]`. Link **liberally** — a link to a page that doesn't exist yet is a *signal*, not an error. It marks a page worth creating. Aim for every page to have inbound and outbound links; orphans are a lint smell.

### Frontmatter
Every wiki page starts with YAML frontmatter (enables Obsidian Dataview queries):

```yaml
---
type: source | entity | concept | note | overview
title: Human Readable Title
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [topic-a, topic-b]
sources: 0          # how many raw sources contribute to this page
status: stub | developing | mature
---
```

For `source` pages add: `source_file: raw/the-file.pdf`, `source_date: YYYY-MM-DD` (publication/origin date if known), `author:`.

### Citations
Every non-obvious claim cites its source page: `... claim text ([[sources/Some Source]])`. When sources disagree, say so explicitly and cite both — surfacing contradictions is a core job, not a failure to resolve.

### Tone
Dense and factual. No filler. Write for a future reader (often future-you) skimming for signal. Prefer short sections with headers over walls of prose.

---

## Operations

### INGEST — adding a source
Trigger: user drops a file in `raw/` and says to process it (or points at a URL / pastes text).

1. **Read** the source fully. For PDFs use the Read tool's `pages`. For images, read surrounding text first, then view the image. For URLs, fetch and save a markdown copy into `raw/` first.
2. **Discuss** key takeaways with the user briefly before writing (unless they asked for unsupervised batch mode). Surface what's new, what's surprising, what conflicts with existing pages.
3. **Write the source page** in `wiki/sources/` — a structured summary: what it is, key claims, notable data, and `[[links]]` to every entity and concept it touches.
4. **Propagate** across the wiki — this is the part that makes the wiki compound. A single source typically touches 10–15 pages:
   - Create or update **entity** pages for every person/org/product/place mentioned.
   - Create or update **concept** pages for every idea/theme/debate.
   - **Revise `overview.md`** if the source shifts the synthesis or thesis.
   - Note **contradictions**: if the new source disputes an existing claim, edit the affected page to flag it (don't silently overwrite) and cite both.
   - Bump `sources:` counts and `updated:` dates on every touched page.
5. **Update `index.md`** — add the new source page and any new entity/concept pages with one-line summaries.
6. **Append to `log.md`** — see format below.
7. **Report** to the user: which pages were created, which updated, any contradictions or open questions surfaced.

### QUERY — answering a question
1. **Read `index.md` first** to find relevant pages, then drill into them. (At larger scale, use search — see Tooling.)
2. Synthesize an answer **with citations** to the wiki pages used.
3. Choose the output form that fits: inline answer, markdown page, comparison table. (Slide decks / charts only if asked.)
4. **Offer to file good answers back** into `wiki/notes/` as a new page — analyses, comparisons, and discovered connections shouldn't vanish into chat. If filed, link it from `index.md` and append a `query` entry to `log.md`.

### LINT — health-checking the wiki
On request, do a maintenance pass and report (don't auto-fix unless told):
- **Contradictions** between pages.
- **Stale claims** superseded by newer sources.
- **Orphan pages** (no inbound links) and **dangling links** (point to nonexistent pages worth creating).
- **Missing pages** — concepts/entities mentioned often but lacking their own page.
- **Missing cross-references** between related pages.
- **Data gaps** a web search could fill, and **good next questions / sources** to pursue.

---

## index.md format

Content catalog, grouped by category. One line per page: link, one-line summary, optional metadata. Update on every ingest and whenever a note is filed.

```markdown
## Overview
- [[overview]] — current synthesis

## Sources (N)
- [[sources/Title]] — one-line summary · source_date · YYYY-MM-DD ingested

## Entities (N)
- [[entities/Name]] — one-line summary · N sources

## Concepts (N)
- [[concepts/Name]] — one-line summary · N sources

## Notes (N)
- [[notes/Title]] — one-line summary · YYYY-MM-DD
```

## log.md format

Append-only. Every entry starts with a grep-able prefix so `grep "^## \[" log.md | tail -5` works:

```markdown
## [YYYY-MM-DD] ingest | Source Title
- created: sources/X, entities/Y
- updated: overview, concepts/Z (+1 source)
- notes: contradiction flagged on concepts/Z; open question about W

## [YYYY-MM-DD] query | short question
- read: entities/Y, concepts/Z → filed notes/Comparison
## [YYYY-MM-DD] lint
- 2 orphans, 1 contradiction, 3 suggested pages
```

---

## Tooling
- At this scale, `index.md` + Obsidian + ripgrep is enough; no embedding RAG needed.
- If the wiki grows past a few hundred pages and `index.md` lookups get unreliable, consider a markdown search engine (e.g. `qmd`, hybrid BM25/vector). Revisit then; don't build it prematurely.
- The vault is plain markdown — it can be a git repo for version history. Commit only when the user asks.

## Principles
- The human curates, directs, and asks. You do everything else.
- Never edit `raw/`.
- Link liberally; flag contradictions; keep `index.md` and `log.md` current — these are what keep the wiki navigable as it grows.
- When a convention proves wrong, fix it here in `CLAUDE.md`.
