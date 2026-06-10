---
type: concept
title: Agent Persona and Memory
created: 2026-06-10
updated: 2026-06-10
tags: [concept, agents, memory]
sources: 1
status: developing
---

# Agent Persona and Memory

What makes each agent in a [[concepts/Multi-agent Simulation]] behave as a distinct individual. In [[entities/MiroFish]], agents have **independent personalities, long-term memory, and behavioral logic** ([[sources/MiroFish (GitHub README)]]).

- **Persona generation** happens in the Environment Setup stage of the [[concepts/MiroFish Workflow]], driven by entity-relationship extraction from the [[concepts/GraphRAG]] graph.
- **Memory** is backed by [[entities/Zep]] Cloud, with "dynamic temporal memory updates" during simulation so agents' state evolves over time.
- Why it matters: realistic divergence between agents is what produces meaningful [[concepts/Swarm Intelligence|emergent]] outcomes rather than uniform behavior.
