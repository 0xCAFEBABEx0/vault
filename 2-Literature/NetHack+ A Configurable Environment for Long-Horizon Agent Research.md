---
title: "NetHack+: A Configurable Environment for Long-Horizon Agent Research"
source: "https://arxiv.org/html/2612.06161v1"
author: "Jonathan Liu, Alex L. Zhang, Seth Karten"
published: "2026-12-03"
created: 2026-12-05
description: "NetHack remains a challenging benchmark for long-horizon decision-making despite extensive research employing reinforcement learning, imitation learning, and language-model agents. A substantial difficulty in NetHack derives from the lack of infrastructure surrounding the game. As a result, we present NetHack+, an upgraded game engine with 17 settings for varying game difficulty, 2.1x the throughput of the NetHack L…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/evaluation
  - keyword/benchmark
  - keyword/agents
---

# NetHack+: A Configurable Environment for Long-Horizon Agent Research

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.06161v1)
- published:: 2026-12-03
- updated:: 2026-12-03
- arxiv_id:: 2612.06161v1
- pdf:: https://arxiv.org/pdf/2612.06161v1
- categories:: cs.CL

## Abstract / Summary
NetHack remains a challenging benchmark for long-horizon decision-making despite extensive research employing reinforcement learning, imitation learning, and language-model agents. A substantial difficulty in NetHack derives from the lack of infrastructure surrounding the game. As a result, we present NetHack+, an upgraded game engine with 17 settings for varying game difficulty, 2.1x the throughput of the NetHack Learning Environment (NLE) at 64 games per thread, and integrations into Gym and Prime Intellect's Verifiers. We accomplish this by refactoring NLE to allow saving and restoring game state, configurable game mechanics, and custom observation and action interfaces embedded in modern LLM harnesses (Prime Agent and Claude Code). We also package a new metric BAL$_{min}$ to reward balanced progression in dungeon depth and experience, motivated by successful human runs and designed to limit rewards for agents that descend without gaining experience. Experimentally, interface improvements and continual harness optimization yield modest gains in BAL$_{min}$, reaching approximately 1.5x baseline performance. To demonstrate the utility of checkpointing, we introduce Prime-Agent-Explore (PAE), an orchestrator-based search algorithm that selects saved checkpoints and guides subsequent exploration. Using 30 attempts with full vision, PAE reaches 11.4% BAL$_{min}$ and 34.7% BAL$_{max}$, improving over the single-life baseline by 8.6x and 3.5x, respectively, and exceeding the best of k independent lives with the same number of attempts by 1.6-2.8x. With fog-of-war, PAE reaches 6.0% BAL$_{min}$ and 30.9% BAL$_{max}$, against 4.0% and 13.2% for the strongest single-life entry on the BALROG leaderboard (GPT-6 Astra). We also evaluate PAE on MiniHack, Crafter, and TextWorld, wh…

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.06161v1)
- [PDF](https://arxiv.org/pdf/2612.06161v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/evaluation #keyword/benchmark #keyword/agents
