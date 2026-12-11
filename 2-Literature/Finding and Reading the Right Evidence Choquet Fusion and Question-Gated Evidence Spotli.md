---
title: "Finding and Reading the Right Evidence: Choquet Fusion and Question-Gated Evidence Spotlighting for Domain-Specific Question Answering"
source: "https://arxiv.org/html/2612.17191v1"
author: "Nasser Alkhulaifi"
published: "2026-12-10"
created: 2026-12-12
description: "We describe our solution to the IEEE CIS challenge on domain-specific question answering, where every team uses the same 32-billion-parameter language model on one GPU within one hour. Once retrieval placed the deciding passage in the context, the remaining errors were judgement errors: confusing look-alike papers, answering from the gist instead of the sentence that answers, and slipping in arithmetic. We address t…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/retrieval
  - keyword/evaluation
  - keyword/research-paper
---

# Finding and Reading the Right Evidence: Choquet Fusion and Question-Gated Evidence Spotlighting for Domain-Specific Question Answering

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.17191v1)
- published:: 2026-12-10
- updated:: 2026-12-10
- arxiv_id:: 2612.17191v1
- pdf:: https://arxiv.org/pdf/2612.17191v1
- categories:: cs.CL, cs.AI

## Abstract / Summary
We describe our solution to the IEEE CIS challenge on domain-specific question answering, where every team uses the same 32-billion-parameter language model on one GPU within one hour. Once retrieval placed the deciding passage in the context, the remaining errors were judgement errors: confusing look-alike papers, answering from the gist instead of the sentence that answers, and slipping in arithmetic. We address them with three inspectable mechanisms: a Choquet integral that fuses the model's own relevance judgement with a hybrid lexical-dense score and a document prior; a question-type gate that repeats the six evidence sentences closest to an explanatory question just before it; and a deterministic verifier that recomputes recognised arithmetic expressions in the answer. Changes were adopted only under decision rules written before their outputs were read, in blind tests on held-out questions. The spotlight increased correct answers from 14 to 16 out of 25 in-sample organiser questions and from 55 to 59 out of 69 held-out explanatory questions (one-sided exact sign test, $p=0.21$). A retrieval-only ablation found that Choquet fusion and its additive counterpart achieved the same top-one and top-five retrieval counts, so we claim interpretability, not accuracy, for its non-additive form. We also report six rejected variants.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.17191v1)
- [PDF](https://arxiv.org/pdf/2612.17191v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/retrieval #keyword/evaluation #keyword/research-paper
