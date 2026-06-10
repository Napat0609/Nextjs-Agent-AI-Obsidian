---
type: overview
title: Overview
created: 2026-06-10
updated: 2026-06-10
sources: 1
status: developing
---

# Overview

This wiki is (so far) about **AI multi-agent simulation for prediction**, seeded by a single source: the [[sources/MiroFish (GitHub README)]].

## Current synthesis
The throughline is [[concepts/Swarm Intelligence]] as a prediction strategy: rather than fitting one model to data, you instantiate a society of LLM agents — each with [[concepts/Agent Persona and Memory|distinct persona and memory]] — let them interact via [[concepts/Multi-agent Simulation]], and read off the emergent aggregate as a forecast. [[entities/MiroFish]] is the worked example of this pattern, pipelining seed material → graph → simulated society → report through its [[concepts/MiroFish Workflow]], on top of [[entities/OASIS]] (by [[entities/CAMEL-AI]]).

## What we know
- The approach is positioned for both serious decision-making (policy/PR rehearsal) and playful use (narrative ending prediction).
- The technical stack leans on existing components: [[concepts/GraphRAG]] for structure, [[entities/Zep]] for memory, OpenAI-compatible LLMs for the agents.

## Open questions
- **Validation:** no accuracy/benchmark data — claims are aspirational marketing from a README.
- **[[entities/BettaFish]] relationship:** how it relates to MiroFish is unclear.
- **The underlying techniques** ([[entities/OASIS]], [[concepts/GraphRAG]]) are only known second-hand; they need their own sources.

_This synthesis will sharpen as more sources are added — especially anything beyond MiroFish's own marketing._
