---
title: "Anytime-Valid LLM Evaluation with Cost-Aware Adaptive Generation Depth"
source: "https://arxiv.org/html/2612.17256v1"
author: "Tatiana Bielakova"
published: "2026-12-10"
created: 2026-12-12
description: "Evaluating an LLM often involves sampling multiple responses to the same task. Because generations from the same task tend to be clustered, they should not be treated as independent experimental units. More generations reduce uncertainty within tasks, while more tasks provide information across tasks. We study this breadth--depth trade-off in sequential paired model comparison using a bounded task-level aGRAPA e-pro…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/retrieval
  - keyword/evaluation
---

# Anytime-Valid LLM Evaluation with Cost-Aware Adaptive Generation Depth

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.17256v1)
- published:: 2026-12-10
- updated:: 2026-12-10
- arxiv_id:: 2612.17256v1
- pdf:: https://arxiv.org/pdf/2612.17256v1
- categories:: cs.LG, cs.CL, stat.ME, stat.ML

## Abstract / Summary
Evaluating an LLM often involves sampling multiple responses to the same task. Because generations from the same task tend to be clustered, they should not be treated as independent experimental units. More generations reduce uncertainty within tasks, while more tasks provide information across tasks. We study this breadth--depth trade-off in sequential paired model comparison using a bounded task-level aGRAPA e-process with generation depth selected predictably from completed tasks. We relate the classical cost-optimal allocation rule to local e-value growth and derive an effect-aware depth under the quadratic aGRAPA approximation. Across the cost scenarios, the data-driven policies averaged over the six discovery-selected HumanEval comparisons differed from the validation-best fixed depths by at most 1.1 percentage points in rejection probability and 1.5 percentage points of budget in restricted decision cost.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.17256v1)
- [PDF](https://arxiv.org/pdf/2612.17256v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/retrieval #keyword/evaluation
