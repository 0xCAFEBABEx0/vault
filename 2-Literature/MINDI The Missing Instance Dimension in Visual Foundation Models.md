---
title: "MINDI: The Missing Instance Dimension in Visual Foundation Models"
source: "https://arxiv.org/html/2612.06304v1"
author: "Florent Chiaroni, Ola Ahmad"
published: "2026-12-03"
created: 2026-12-06
description: "Modern visual foundation models have demonstrated remarkable semantic representation capabilities. Yet, their dense features often lack the instance-level discrimination needed to separate individual objects, particularly those belonging to the same category. As a result, extracting instance-level predictions from frozen backbones commonly requires sophisticated task-specific decoders. We challenge this paradigm wit…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/ai
  - keyword/evaluation
  - keyword/benchmark
---

# MINDI: The Missing Instance Dimension in Visual Foundation Models

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.06304v1)
- published:: 2026-12-03
- updated:: 2026-12-03
- arxiv_id:: 2612.06304v1
- pdf:: https://arxiv.org/pdf/2612.06304v1
- categories:: cs.CV, cs.AI

## Abstract / Summary
Modern visual foundation models have demonstrated remarkable semantic representation capabilities. Yet, their dense features often lack the instance-level discrimination needed to separate individual objects, particularly those belonging to the same category. As a result, extracting instance-level predictions from frozen backbones commonly requires sophisticated task-specific decoders. We challenge this paradigm with MINDI, a representation-learning framework that explicitly incorporates category-agnostic instance discrimination into visual foundation models while preserving their semantic capabilities. By jointly optimizing instance discrimination and semantic knowledge distillation, MINDI learns complementary representations within a single backbone. Extensive experiments across six diverse benchmarks (COCO, PASCAL VOC, Cityscapes, ADE20K, LVIS, and iSAID) demonstrate improved instance separability and successful transfer to unseen categories and visual domains, while retaining competitive semantic quality. MINDI-L/16 substantially improves instance ARI over the original DINOv3-L/16 by 20.7 points on LVIS novel, whose vocabulary comprises 1,124 categories, all unseen during MINDI supervision. Crucially, the resulting frozen features support effective instance segmentation through a non-parametric procedure, without a learned downstream decoder or gradient-based adaptation. This direct usability underscores the value of learning instance-discriminative structure within the backbone itself. Code will be made publicly available.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.06304v1)
- [PDF](https://arxiv.org/pdf/2612.06304v1)
- [Mask-supervised Object-centric Representation Learning with LeJEPA](https://arxiv.org/abs/2607.02404) (2026, citations: 1)
- [TIPSv2: Advancing Vision-Language Pretraining with Enhanced Patch-Text Alignment](https://arxiv.org/abs/2604.12012) (2026, citations: 36)
- [INSID3: Training-Free In-Context Segmentation with DINOv3](https://arxiv.org/abs/2603.28480) (2026, citations: 45)
- [Finding Distributed Object-Centric Properties in Self-Supervised Transformers](https://arxiv.org/abs/2603.26127) (2026, citations: 7)
- [V-JEPA 2.1: Unlocking Dense Features in Video Self-Supervised Learning](https://arxiv.org/abs/2603.14482) (2026, citations: 237)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/ai #keyword/evaluation #keyword/benchmark
