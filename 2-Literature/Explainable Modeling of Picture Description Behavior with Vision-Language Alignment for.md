---
title: "Explainable Modeling of Picture Description Behavior with Vision-Language Alignment for Alzheimer's Detection"
source: "https://arxiv.org/html/2612.02381v1"
author: "Lukas Mulzer, Tomás Arias-Vergara, Andreas Maier, Christian Bergler, Paula Andrea Pérez-Toro"
published: "2026-12-01"
created: 2026-12-03
description: "Alzheimer's disease (AD) is a growing global health burden, yet established diagnostic pathways, which combine cognitive testing, neuroimaging, and fluid biomarkers, remain invasive, costly, or of limited accessibility. Picture description speech offers a low-cost, non-invasive window onto early cognitive and linguistic change, but the high-performing models applied to it are typically opaque, limiting clinical inte…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/multimodal
  - keyword/retrieval
  - keyword/evaluation
  - keyword/safety
---

# Explainable Modeling of Picture Description Behavior with Vision-Language Alignment for Alzheimer's Detection

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.02381v1)
- published:: 2026-12-01
- updated:: 2026-12-01
- arxiv_id:: 2612.02381v1
- pdf:: https://arxiv.org/pdf/2612.02381v1
- categories:: cs.AI, cs.CL

## Abstract / Summary
Alzheimer's disease (AD) is a growing global health burden, yet established diagnostic pathways, which combine cognitive testing, neuroimaging, and fluid biomarkers, remain invasive, costly, or of limited accessibility. Picture description speech offers a low-cost, non-invasive window onto early cognitive and linguistic change, but the high-performing models applied to it are typically opaque, limiting clinical interpretability. We investigate whether pragmatic and temporal-acoustic markers derived from "Cookie Theft" picture descriptions can support interpretable AD classification. Using the Pitt Corpus, we extracted features through sentence-image alignment with vision-language models, capturing which picture regions were described, whether each region was mentioned or omitted, the spatial trajectory of topic switches, and discretized speech-pacing markers derived from forced alignment. These features were classified with three transparent models at session and patient level. At the session level, the classifiers reached AUCs of up to 0.742; Patient-level aggregation further improved 29 of 30 metric-configuration pairs: the best patient-level configuration achieved an accuracy of 0.746, sensitivity of 0.762, specificity of 0.715, F1 score of 0.799, and AUC of 0.819. Adding discretized pacing features did not improve classification. Feature-importance analysis showed that picture-content markers dominate, followed by pause-based temporal-acoustic features. Description-process maps and CLIP sentence-image alignment evaluation further supported interpretation of individual and group-level patterns. Pragmatic and temporal-acoustic markers, combined with interpretable models and patient-level aggregation, enable transparent AD classification from picture-description speec…

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.02381v1)
- [PDF](https://arxiv.org/pdf/2612.02381v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/multimodal #keyword/retrieval #keyword/evaluation #keyword/safety
