---
title: "Diffusion Adaptation Under Distribution Shifts via Distributionally Robust Optimization"
source: "https://arxiv.org/html/2612.06059v1"
author: "Zifan Wang, Amir Mohammad Karimi Mamaghan, Riccardo De Santi, Ya-Ping Hsieh, Stefan Bauer, Michael M. Zavlanos, Andreas Krause, Karl H. Johansson"
published: "2026-12-03"
created: 2026-12-07
description: "Fine-tuning pretrained diffusion models to optimize downstream utilities is central to their real-world deployment. Existing fine-tuning methods typically optimize average performance under the training distribution but can be vulnerable to test-time distribution shifts. We study shifts in group proportions, such as changes in the relative frequencies of text-prompt categories or protein-backbone classes. To address…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/nlp
  - keyword/diffusion
  - keyword/retrieval
  - keyword/evaluation
  - keyword/machine-learning
---

# Diffusion Adaptation Under Distribution Shifts via Distributionally Robust Optimization

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.06059v1)
- published:: 2026-12-03
- updated:: 2026-12-03
- arxiv_id:: 2612.06059v1
- pdf:: https://arxiv.org/pdf/2612.06059v1
- categories:: cs.LG, cs.AI

## Abstract / Summary
Fine-tuning pretrained diffusion models to optimize downstream utilities is central to their real-world deployment. Existing fine-tuning methods typically optimize average performance under the training distribution but can be vulnerable to test-time distribution shifts. We study shifts in group proportions, such as changes in the relative frequencies of text-prompt categories or protein-backbone classes. To address these shifts, we propose Group Distributionally Robust Generative Optimization (GDRGO), which maximizes worst-case expected reward over a prescribed uncertainty set of group mixtures. Unlike prior approaches that alternate between group-weight estimation and model update, we derive an exact reformulation that decomposes GDRGO into a lightweight group-weight optimization followed by a single fine-tuning run with a specific reward. This decomposition allows to bypass repeated model evaluation to update adversarial group weights during fine-tuning, substantially improving computational efficiency. Experiments on 2D illustrative settings, text-to-image generation with continuous diffusion models, and protein inverse folding with discrete diffusion models demonstrate the practical effectiveness of GDRGO.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.06059v1)
- [PDF](https://arxiv.org/pdf/2612.06059v1)
- [Efficient Tail-Aware Generative Optimization via Flow Model Fine-Tuning](https://arxiv.org/abs/2602.16796) (2026, citations: 11)
- [Group Distributionally Robust Optimization-Driven Reinforcement Learning for LLM Reasoning](https://arxiv.org/abs/2601.19280) (2026, citations: 16)
- [Flow Density Control: Generative Optimization Beyond Entropy-Regularized Fine-Tuning](https://arxiv.org/abs/2511.22640) (2025, citations: 23)
- [DiffusionNFT: Online Diffusion Reinforcement with Forward Process](https://arxiv.org/abs/2509.16117) (2025, citations: 321)
- [Provable Maximum Entropy Manifold Exploration via Diffusion Models](https://arxiv.org/abs/2506.15385) (2025, citations: 19)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/nlp #keyword/diffusion #keyword/retrieval #keyword/evaluation #keyword/machine-learning
