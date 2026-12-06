---
title: "Diffusion-Based View Synthesis Revisited"
source: "https://arxiv.org/html/2612.06207v1"
author: "Jian Zhang, Bangya Liu, Nuo Chen, Hao Wang, Sisong Bei, Xinyu Gong, Gordon Wetzstein, Yipeng Wang, Zhiwen Fan"
published: "2026-12-03"
created: 2026-12-07
description: "Pretrained video diffusion models offer strong priors for novel view synthesis (NVS), yet existing adaptations either depend on explicit 3D geometry or apply invasive conditioning that alters the backbone's native representations. In this work, we revisit how video diffusion models are adapted for NVS, guided by one principle: preserve what the frozen backbone already does well and train only what it lacks. Probing…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/multimodal
  - keyword/diffusion
  - keyword/evaluation
  - keyword/benchmark
  - keyword/machine-learning
---

# Diffusion-Based View Synthesis Revisited

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.06207v1)
- published:: 2026-12-03
- updated:: 2026-12-03
- arxiv_id:: 2612.06207v1
- pdf:: https://arxiv.org/pdf/2612.06207v1
- categories:: cs.CV, cs.GR, cs.LG, cs.RO

## Abstract / Summary
Pretrained video diffusion models offer strong priors for novel view synthesis (NVS), yet existing adaptations either depend on explicit 3D geometry or apply invasive conditioning that alters the backbone's native representations. In this work, we revisit how video diffusion models are adapted for NVS, guided by one principle: preserve what the frozen backbone already does well and train only what it lacks. Probing a frozen video model, we find that it can already transfer content from a reference view to a target view; what it lacks is precise camera control. We further analyze camera control fidelity across existing conditioning paradigms and introduce an architecture that accurately routes conditioning signals to their target frames. This design lets a single model handle both sparse-view and continuous-trajectory NVS, closing a longstanding divide between the two. Combining this architecture with carefully designed training and data recipes, our model, ViewNeXt, achieves the best perceptual quality across a wide range of benchmarks and more accurate camera control than geometry-conditioned methods. Remarkably, the entire training curriculum takes only 650 GPU hours, further substantiating our principle.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.06207v1)
- [PDF](https://arxiv.org/pdf/2612.06207v1)
- [VGGT-Diff: Visual Geometry Meets Diffusion for Sparse-View Novel View Synthesis](https://arxiv.org/abs/2609.33253) (2026, citations: 6)
- [RoGe: Novel View Synthesis via End-to-End Implicit Reconstruction and Generation](https://arxiv.org/abs/2609.02847) (2026, citations: 5)
- [SolarWM: Open Data and Scalable Training for Long-Horizon Video World Models](https://arxiv.org/abs/2609.02886) (2026, citations: 42)
- [FixAnything: 3D-Consistent Rendering Refinement via Video Generative Priors](https://arxiv.org/abs/2608.23549) (2026, citations: 8)
- [ShotPlan: Cinematic Video Generation with Learnable Planning Token](https://arxiv.org/abs/2607.17675) (2026, citations: 3)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/multimodal #keyword/diffusion #keyword/evaluation #keyword/benchmark #keyword/machine-learning
