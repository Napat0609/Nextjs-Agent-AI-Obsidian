---
type: concept
title: Multi-agent Simulation
created: 2026-06-10
updated: 2026-06-10
tags: [concept, simulation, multi-agent]
sources: 1
status: developing
---

# Multi-agent Simulation

The mechanism by which [[concepts/Swarm Intelligence]] is operationalized: construct a parallel digital world populated by many LLM-driven agents, each with [[concepts/Agent Persona and Memory|personality, memory, and behavioral logic]], and let them interact and evolve to produce emergent, predictable-in-aggregate behavior ([[sources/MiroFish (GitHub README)]]).

In [[entities/MiroFish]] this runs on [[entities/OASIS]] (by [[entities/CAMEL-AI]]) with **dual-platform parallel simulation** and dynamic temporal memory updates. Users can inject variables "from a God's-eye view" mid-simulation to test counterfactuals.

- Realized via: [[concepts/MiroFish Workflow]].
- Related: [[concepts/GraphRAG]] (builds the relationship graph the simulation runs over).
