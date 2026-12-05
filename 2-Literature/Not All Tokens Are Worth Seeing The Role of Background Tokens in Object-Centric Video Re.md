---
title: "Not All Tokens Are Worth Seeing: The Role of Background Tokens in Object-Centric Video Reasoning"
source: "https://arxiv.org/html/2612.06293v1"
author: "Saman Motamed, Minghao Chen, Luc Van Gool, Iro Laina"
published: "2026-12-03"
created: 2026-12-06
description: "Many visual question answering (VQA) tasks on video depend on how specific objects move, change and interact, such as which one moved, what hit it, how many landed in a basket, or whether what happened was physically plausible. A person could answer such questions from a clip that shows only the objects, with everything else blanked out. Is that enough for a video language model (VLM), and if not, what else does it…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/transformer
  - keyword/language-model
  - keyword/nlp
  - keyword/multimodal
  - keyword/evaluation
  - keyword/benchmark
  - keyword/reasoning
  - keyword/machine-learning
---

# Not All Tokens Are Worth Seeing: The Role of Background Tokens in Object-Centric Video Reasoning

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.06293v1)
- published:: 2026-12-03
- updated:: 2026-12-03
- arxiv_id:: 2612.06293v1
- pdf:: https://arxiv.org/pdf/2612.06293v1
- categories:: cs.CV, cs.AI

## Abstract / Summary
Many visual question answering (VQA) tasks on video depend on how specific objects move, change and interact, such as which one moved, what hit it, how many landed in a basket, or whether what happened was physically plausible. A person could answer such questions from a clip that shows only the objects, with everything else blanked out. Is that enough for a video language model (VLM), and if not, what else does it need to see? To address this question, we analyze object-centric reasoning in VLMs, tracing which visual tokens carry information about individual objects. For this analysis, we build two synthetic video benchmarks with training splits and exact per-object masks, one on physical plausibility, and one on causes, counterfactuals and counts. We train two state-of-the-art VLMs, Qwen3-VL-8B and InternVL3.5-8B, on the training splits of both benchmarks with a single recipe, varying only which visual tokens they see. We find that object tokens alone fall short of the full-token counterparts, but adding the halo of tokens around each object closes the gap. Our analysis shows that the vision encoder places object information in surrounding tokens, selected by position rather than image content, through their direct attention to the object. Building on these findings, we propose HaloTok, a token pruning method that uses a small trained head to predict object locations, keeps those tokens with their halo, and drops all other patches before the vision encoder. Across both synthetic benchmarks and real videos from Perception Test, HaloTok performs comparably to the full-token models for both VLMs, with no significant loss in any setting, using about half the tokens and up to twice the training speed.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.06293v1)
- [PDF](https://arxiv.org/pdf/2612.06293v1)
- [Rescuing Your Pruning: Rethinking Visual Token Pruning and Post-Training Recovery in MLLMs](https://arxiv.org/abs/2610.33688) (2026, citations: 1)
- [FlashGaze: Training-Free Multi-Scale Patch Pruning For Efficient Video Understanding](https://arxiv.org/abs/2610.04225) (2026, citations: 1)
- [VBVR-Pro: A Scalable and Verifiable Suite for Native Visual Reasoning](https://arxiv.org/abs/2608.26105) (2026, citations: 14)
- [Mechanisms of Object Localization in Vision-Language Models](https://arxiv.org/abs/2605.19792) (2026, citations: 10)
- [PixelPrune: Pixel-Level Adaptive Visual Token Reduction via Predictive Coding](https://arxiv.org/abs/2604.00886) (2026, citations: 8)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/transformer #keyword/language-model #keyword/nlp #keyword/multimodal #keyword/evaluation #keyword/benchmark #keyword/reasoning #keyword/machine-learning
