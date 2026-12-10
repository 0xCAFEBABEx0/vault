---
title: "Rethinking Calibration for Vision-Language Model Weight Pruning: Source Selection, Stream Design, and Module-Specific Sensitivity"
source: "https://arxiv.org/html/2612.15336v1"
author: "Hanyun Cui, Fansen Meng, Yuan Meng, Yufeng Yao, Kangye Ji, Zhi Wang"
published: "2026-12-09"
created: 2026-12-11
description: "Weight pruning provides an effective means of deploying vision-language models (VLMs) under resource constraints. However, existing methods typically rely on a fixed calibration dataset and a shared multimodal forward stream across heterogeneous modules, leaving the optimization potential of calibration data largely unexplored. In this work, we present the first systematic study of this overlooked design space and e…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/multimodal
  - keyword/evaluation
  - keyword/benchmark
  - keyword/machine-learning
---

# Rethinking Calibration for Vision-Language Model Weight Pruning: Source Selection, Stream Design, and Module-Specific Sensitivity

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.15336v1)
- published:: 2026-12-09
- updated:: 2026-12-09
- arxiv_id:: 2612.15336v1
- pdf:: https://arxiv.org/pdf/2612.15336v1
- categories:: cs.CV, cs.CL, cs.LG

## Abstract / Summary
Weight pruning provides an effective means of deploying vision-language models (VLMs) under resource constraints. However, existing methods typically rely on a fixed calibration dataset and a shared multimodal forward stream across heterogeneous modules, leaving the optimization potential of calibration data largely unexplored. In this work, we present the first systematic study of this overlooked design space and explore two fundamental questions: what calibration data should be used, and how should it be used across heterogeneous VLM modules? Specifically, across five VLM backbones spanning frozen and multimodally adapted language models, representative pruning families, and four evaluation benchmarks, we establish three key findings. First, task matching is an unreliable calibration-source heuristic. Input-representation proximity to the evaluation data does not predict post-pruning activation fidelity. Second, joint and factorized calibration are not interchangeable. A shared multimodal stream favors visual-token fidelity at the expense of textual representations, and the preferred stream is governed by whether the language model underwent multimodal adaptation during training. Third, factorization exposes asymmetric source requirements across modules that source diversity alone cannot explain. The vision encoder remains broadly robust across natural-image sources and visual domain shifts, whereas the language model degrades with generic web text and benefits from text that preserves visually grounded linguistic structure. Overall, our study reframes calibration from a fixed procedural step into a practical optimization dimension for VLM pruning, revealing cross-modal heterogeneity as a key to unlocking the performance potential of model compression.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.15336v1)
- [PDF](https://arxiv.org/pdf/2612.15336v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/multimodal #keyword/evaluation #keyword/benchmark #keyword/machine-learning
