# Log

Append-only chronological record of wiki activity. Each entry starts with `## [YYYY-MM-DD] <op> | <title>` so it's greppable:
`grep "^## \[" log.md | tail -5`

## [2026-06-10] init
- Scaffolded wiki: CLAUDE.md schema, index.md, log.md, overview.md, raw/ and wiki/ structure.
- No sources ingested yet.

## [2026-06-10] ingest | MiroFish (GitHub README)
- created: sources/MiroFish (GitHub README)
- created entities: MiroFish, OASIS, CAMEL-AI, Zep, Shanda Group, BettaFish
- created concepts: Swarm Intelligence, Multi-agent Simulation, Agent Persona and Memory, GraphRAG, MiroFish Workflow
- updated: overview (stub → developing synthesis), index
- notes: source is marketing-only (no validation data); open questions — BettaFish↔MiroFish relationship, OASIS/GraphRAG known only second-hand

## [2026-06-10] query | summarize MiroFish in EN + TH
- read: entities/MiroFish, concepts/* → filed notes/MiroFish Explainer (EN-TH)

## [2026-06-10] note | CLO Portal color schema
- created: notes/CLO Portal Color Schema (Figma team library → Tailwind v4 design tokens)
- updated: index
- notes: paired with PR Napat0609/Nextjs-AI-agent#1 (globals.css color tokens)
