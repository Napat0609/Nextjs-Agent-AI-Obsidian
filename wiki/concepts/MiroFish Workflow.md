---
type: concept
title: MiroFish Workflow
created: 2026-06-10
updated: 2026-06-10
tags: [concept, workflow, pipeline]
sources: 1
status: developing
---

# MiroFish Workflow

The five-stage pipeline [[entities/MiroFish]] runs from seed material to interactive prediction ([[sources/MiroFish (GitHub README)]]):

1. **Graph Building** — seed extraction, individual/collective memory injection, [[concepts/GraphRAG]] construction.
2. **Environment Setup** — entity-relationship extraction, persona generation, agent configuration injection → [[concepts/Agent Persona and Memory]].
3. **Simulation** — dual-platform parallel [[concepts/Multi-agent Simulation]], auto-parse of prediction requirements, dynamic temporal memory updates.
4. **Report Generation** — a ReportAgent with a rich toolset interacts deeply with the post-simulation environment to produce the prediction report.
5. **Deep Interaction** — the user chats with any agent in the simulated world and with the ReportAgent.

Underlying engine: [[entities/OASIS]]. Memory: [[entities/Zep]].
