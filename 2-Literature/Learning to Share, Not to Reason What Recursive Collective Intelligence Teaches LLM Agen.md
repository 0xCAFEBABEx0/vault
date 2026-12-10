---
title: "Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups"
source: "https://arxiv.org/html/2612.15369v1"
author: "Di Zhu, Zihan Chen, Lei Nico Zheng"
published: "2026-12-09"
created: 2026-12-11
description: "Recursive collective intelligence (RCI) is the collective counterpart of recursive self-improvement: a group of large language model (LLM) agents is trained on its own verified discussions, generation after generation, and its accuracy on tasks with distributed information rises without answer labels. We ask what such a multi-agent system learns. We rebuild the RCI chain of He et al. (2026) with a 4B model and low-r…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/reasoning
  - keyword/agents
  - keyword/machine-learning
---

# Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.15369v1)
- published:: 2026-12-09
- updated:: 2026-12-09
- arxiv_id:: 2612.15369v1
- pdf:: https://arxiv.org/pdf/2612.15369v1
- categories:: cs.CL, cs.AI, cs.LG, cs.MA

## Abstract / Summary
Recursive collective intelligence (RCI) is the collective counterpart of recursive self-improvement: a group of large language model (LLM) agents is trained on its own verified discussions, generation after generation, and its accuracy on tasks with distributed information rises without answer labels. We ask what such a multi-agent system learns. We rebuild the RCI chain of He et al. (2026) with a 4B model and low-rank adapters on one consumer GPU, run four generations in two independent lineages, and write group accuracy as a sum over the number of private facts available to an agent. The distribution of available facts measures sharing, accuracy at a given number of facts measures reasoning, and 7,326 runs let us measure both. (1) Sharing improves in every generation: the share of runs with every private fact stated rises from 0 to about 0.86, while accuracy reaches 0.80 after one generation and gains only 0.03 in the next three. (2) Reasoning does not move: on HiddenBench an agent with every fact available is right 0.84 to 0.89 of the time in every generation, and one curve per lineage reproduces the accuracy of all eight trained models within 0.03. With that curve fixed, accuracy under RCI is bounded by 0.86 to 0.87, below the 0.92 of one agent given every fact. (3) One generation of RCI is worth two extra copies of every fact, and a model of transmission and integration predicts accuracy at each level of redundancy: training makes facts arrive, and an arrived fact is used about four times in five. (4) Recursion needs the group's latest output: continuing on the untrained model's output loses sharing and costs 0.10 to 0.14 in accuracy at the third generation. On hidden-profile tasks, RCI removes a communication failure and leaves the reasoning of the members where…

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.15369v1)
- [PDF](https://arxiv.org/pdf/2612.15369v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/reasoning #keyword/agents #keyword/machine-learning
