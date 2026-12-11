---
title: "Weighted Copula-Veto for Robust and Efficient Layer Pruning of Large Language Models"
source: "https://arxiv.org/html/2612.17189v1"
author: "Miyeon Kim, Yoonseo Chung, Richeng Xuan, Soo Kyung Kim, Hyunsoo Cho"
published: "2026-12-10"
created: 2026-12-12
description: "Layer pruning provides direct wall-clock acceleration for Large Language Models (LLMs), but existing methods typically rely on a single evaluation metric---such as loss sensitivity, cosine similarity, or perplexity---to select pruning layers. Our preliminary analysis reveals that these metrics capture complementary structural properties, and their integration is most effective under a conservative veto strategy, whi…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/evaluation
  - keyword/machine-learning
---

# Weighted Copula-Veto for Robust and Efficient Layer Pruning of Large Language Models

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.17189v1)
- published:: 2026-12-10
- updated:: 2026-12-10
- arxiv_id:: 2612.17189v1
- pdf:: https://arxiv.org/pdf/2612.17189v1
- categories:: cs.CL

## Abstract / Summary
Layer pruning provides direct wall-clock acceleration for Large Language Models (LLMs), but existing methods typically rely on a single evaluation metric---such as loss sensitivity, cosine similarity, or perplexity---to select pruning layers. Our preliminary analysis reveals that these metrics capture complementary structural properties, and their integration is most effective under a conservative veto strategy, which safeguards a layer if even a single metric strongly opposes its removal. Building on this foundation, we propose CoVeR (Copula-Veto based Restoration), a framework grounded in the copula function to conservatively safeguard essential representations. Furthermore, CoVeR reconstructs the excised layer dynamics by training an adaptive low-rank module, integrating residual learning and non-linear activations to ease optimization and ensure expressive power. Validated on LLaMA2 and Qwen3 across 20-60% sparsity, CoVeR consistently achieves state-of-the-art or competitive accuracy with $\sim 4\times$ reduction in trainable parameters compared to standard baselines.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.17189v1)
- [PDF](https://arxiv.org/pdf/2612.17189v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/evaluation #keyword/machine-learning
