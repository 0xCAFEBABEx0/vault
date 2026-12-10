---
title: "MAPP: Cross-Lingual Transfer through Representation Alignment with Performance-Gap Probing"
source: "https://arxiv.org/html/2612.15402v1"
author: "Ruoxi Liu, Philipp Koehn"
published: "2026-12-09"
created: 2026-12-11
description: "Cross-lingual representation alignment aims to improve large language model (LLM) performance in low-resource languages by encoding semantically equivalent inputs similarly across languages. This approach is motivated by the observed correlation between performance gaps relative to English and differences in middle-layer representations. Common alignment objectives, such as distance-based and contrastive losses, rew…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/safety
---

# MAPP: Cross-Lingual Transfer through Representation Alignment with Performance-Gap Probing

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.15402v1)
- published:: 2026-12-09
- updated:: 2026-12-09
- arxiv_id:: 2612.15402v1
- pdf:: https://arxiv.org/pdf/2612.15402v1
- categories:: cs.CL

## Abstract / Summary
Cross-lingual representation alignment aims to improve large language model (LLM) performance in low-resource languages by encoding semantically equivalent inputs similarly across languages. This approach is motivated by the observed correlation between performance gaps relative to English and differences in middle-layer representations. Common alignment objectives, such as distance-based and contrastive losses, reward complete match between the representations of parallel sentences without explicitly distinguishing task-relevant differences from language identity. In a controlled steering experiment where we decompose cross-lingual representation differences into language and performance components, we find that steering along the full representation difference not only erodes output-language identity, but also yields smaller performance gains compared to steering along the estimated performance component. In practice, obtaining such a language agnostic alignment signal through decomposition is difficult, and often relies on the assumption that language-specific information can be separated from task-relevant content by a fixed linear transformation. We instead ask if we can *learn* the alignment signal directly through *probing*. We propose MAPP (Multilingual Alignment through Performance-gap Probing), which trains nonlinear probes on multilingual parallel middle-layer representations using machine translation performance gaps as supervision, then uses their scores in new domains to guide LLM alignment. Across three tasks, MAPP yields larger performance gains than the distance-based and contrastive alignment baselines while preserving output-language identity.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.15402v1)
- [PDF](https://arxiv.org/pdf/2612.15402v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/safety
