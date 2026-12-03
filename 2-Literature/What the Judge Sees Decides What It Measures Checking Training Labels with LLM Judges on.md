---
title: "What the Judge Sees Decides What It Measures: Checking Training Labels with LLM Judges on Verifiable Financial QA"
source: "https://arxiv.org/html/2612.04322v1"
author: "Jekaterina Novikova, Lovedeep Gondara, Sagarika Suresh, Jack Ji, Jithin Pradeep"
published: "2026-12-02"
created: 2026-12-04
description: "LLM judges and model agreement are increasingly used as inexpensive substitutes for answer keys, yet it is often unclear what these signals actually measure. We study this question using 19,269 financial QA items whose reference answers can be verified by executing their calculations, together with constructed wrong answers. Five LLM judges score answer support and question determinacy. We find that what a judge see…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/machine-learning
---

# What the Judge Sees Decides What It Measures: Checking Training Labels with LLM Judges on Verifiable Financial QA

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.04322v1)
- published:: 2026-12-02
- updated:: 2026-12-02
- arxiv_id:: 2612.04322v1
- pdf:: https://arxiv.org/pdf/2612.04322v1
- categories:: cs.CL, cs.AI

## Abstract / Summary
LLM judges and model agreement are increasingly used as inexpensive substitutes for answer keys, yet it is often unclear what these signals actually measure. We study this question using 19,269 financial QA items whose reference answers can be verified by executing their calculations, together with constructed wrong answers. Five LLM judges score answer support and question determinacy. We find that what a judge sees can change the construct it measures. When the stated answer is visible, a question intended to measure whether the context determines a unique answer also discriminates correct from wrong answers; for the larger tested judges, its normalized wrong-answer discrimination reaches 94-99% of the support question's. Rewording the instruction reduces this effect little, whereas hiding the answer eliminates pairwise discrimination by construction while preserving substantial variation in determinacy scores. We then examine unanimous model-reference disagreements, which agreement-based checks cannot distinguish by definition. On these items, each of four judges, including the generating model judging itself, separates correct from disagreeing items better when scoring the verified reference answer (AUROC 0.64-0.75; 0.80-0.86 on FinQA) than when scoring the model's answer (0.49-0.62), a paired gap of 0.13-0.17. The judges also side with the model against the reference on largely the same items. These results show that repeatability alone does not establish measurement validity and that the judge's information set should be treated as part of the measurement protocol.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.04322v1)
- [PDF](https://arxiv.org/pdf/2612.04322v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/machine-learning
