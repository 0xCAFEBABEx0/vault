---
title: "Can Language Models Learn from Failures Alone at Test Time?"
source: "https://arxiv.org/html/2612.15433v1"
author: "Songtao Wang, Quang Hieu Pham, Xi Ye"
published: "2026-12-09"
created: 2026-12-11
description: "Test-time training (TTT), where language models (LMs) undergo parameter updates during inference, has emerged as a promising approach for adapting LMs to individual problems. Prior work on problem-specific TTT often operates in hill-climbing settings, where candidate solutions can be evaluated with a fine-grained scalar reward. This paper asks: how far can test-time training go when learning only from failures, with…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/evaluation
  - keyword/machine-learning
  - keyword/research-paper
---

# Can Language Models Learn from Failures Alone at Test Time?

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.15433v1)
- published:: 2026-12-09
- updated:: 2026-12-09
- arxiv_id:: 2612.15433v1
- pdf:: https://arxiv.org/pdf/2612.15433v1
- categories:: cs.LG, cs.CL

## Abstract / Summary
Test-time training (TTT), where language models (LMs) undergo parameter updates during inference, has emerged as a promising approach for adapting LMs to individual problems. Prior work on problem-specific TTT often operates in hill-climbing settings, where candidate solutions can be evaluated with a fine-grained scalar reward. This paper asks: how far can test-time training go when learning only from failures, without such fine-grained feedback? We adapt a range of existing optimization methods to this regime and propose Controlled Redistribution (CoRed), which treats failure-only TTT as controlled reshaping of the model's token-level predictive distribution. Across countdown games, math, and code tasks, CoRed improves both solvability and sample efficiency. On challenging math problems, CoRed enables Qwen3-4B-Instruct to solve more than as many problems as the frozen base model within 4,096 attempts, while substantially reducing the number of attempts required to reach the first correct solution on problems that the base model can eventually solve within 4,096 attempts. Our results demonstrate that substantial test-time adaptation is possible even when learning from failures alone.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.15433v1)
- [PDF](https://arxiv.org/pdf/2612.15433v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/evaluation #keyword/machine-learning #keyword/research-paper
