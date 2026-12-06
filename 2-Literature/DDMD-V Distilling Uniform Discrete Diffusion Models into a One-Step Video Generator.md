---
title: "DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator"
source: "https://arxiv.org/html/2612.06298v1"
author: "Jinbin Bai, Yuanzhi Zhu, Zheng Lu, Aosong Feng, Zijian Zhou, Jason Li, Ming-Hsuan Yang"
published: "2026-12-03"
created: 2026-12-07
description: "Discrete diffusion has emerged as a competitive paradigm for visual generation, yet high-quality generation still relies on repeated refinement steps, limiting its use in low-latency interactive video generation. Compressing this process into a single forward pass is particularly challenging for video, where tens of thousands of categorical variables must jointly establish coherent spatial structure and temporal dyn…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/multimodal
  - keyword/diffusion
  - keyword/evaluation
  - keyword/machine-learning
---

# DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.06298v1)
- published:: 2026-12-03
- updated:: 2026-12-03
- arxiv_id:: 2612.06298v1
- pdf:: https://arxiv.org/pdf/2612.06298v1
- categories:: cs.LG, cs.CV

## Abstract / Summary
Discrete diffusion has emerged as a competitive paradigm for visual generation, yet high-quality generation still relies on repeated refinement steps, limiting its use in low-latency interactive video generation. Compressing this process into a single forward pass is particularly challenging for video, where tens of thousands of categorical variables must jointly establish coherent spatial structure and temporal dynamics without subsequent correction. In this work, we present DDMD-V, to our knowledge the first one-step distillation framework for uniform discrete diffusion video generation. DDMD-V extends on-policy distribution matching to the uniform discrete diffusion setting, using student-induced intermediate states along the teacher's metric-dependent corruption path. To complement token-level distribution matching, we further introduce spatiotemporal adversarial regularization in the FSQ embedding space, providing a learned signal over multi-token spatial and temporal configurations. Distilled from URSA-1.7B, our student Mei generates a 49-frame $320\times512$ video comprising 33,280 discrete tokens in a single network forward pass. It achieves a VBench Total of 82.25 compared with 81.75 for the 50-step teacher, while reducing the number of function evaluations (NFEs) from 100 to one when counting the teacher's conditional and unconditional guidance branches. With BF16 inference, Mei reaches a generation throughput of more than 50 video frames per second on a single H200 GPU. These results demonstrate that a strong discrete video diffusion model can be distilled into a one-step generator with comparable performance, providing a promising path toward low-latency generative video models.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.06298v1)
- [PDF](https://arxiv.org/pdf/2612.06298v1)
- [Nemotron-Labs-Diffusion-Image: Advancing Masked Discrete Diffusion for High-Resolution Image Synthesis](https://arxiv.org/abs/2606.29814) (2026, citations: 5)
- [Causal-rCM: A Unified Teacher-Forcing and Self-Forcing Open Recipe for Autoregressive Diffusion Distillation in Streaming Video Generation and Interactive World Models](https://arxiv.org/abs/2606.25473) (2026, citations: 51)
- [OmniGen-AR: AutoRegressive Any-to-Image Generation](https://arxiv.org/abs/2606.09156) (2026, citations: 8)
- [AAD-1: Asymmetric Adversarial Distillation for One-Step Autoregressive Video Generation](https://arxiv.org/abs/2606.03972) (2026, citations: 7)
- [One-Forcing: Towards Stable One-Step Autoregressive Video Generation](https://arxiv.org/abs/2605.23458) (2026, citations: 24)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/multimodal #keyword/diffusion #keyword/evaluation #keyword/machine-learning
