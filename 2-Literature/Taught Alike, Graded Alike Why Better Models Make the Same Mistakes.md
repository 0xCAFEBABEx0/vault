---
title: "Taught Alike, Graded Alike: Why Better Models Make the Same Mistakes"
source: "https://arxiv.org/html/2612.02380v1"
author: "Liang Yue, Eric A. Vance"
published: "2026-12-01"
created: 2026-12-03
description: "When twelve frontier models from three labs agree against MMLU's answer key, the key is wrong on all 63 of those questions that experts or published sources can settle. The 142 public reward models of 17 developers err so alike that they count as 2.6 independent ones. When thirteen graders, the human vote among them, rank thirteen groups of reward models, they crown eleven different champions. Such shared errors and…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/evaluation
  - keyword/benchmark
---

# Taught Alike, Graded Alike: Why Better Models Make the Same Mistakes

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.02380v1)
- published:: 2026-12-01
- updated:: 2026-12-01
- arxiv_id:: 2612.02380v1
- pdf:: https://arxiv.org/pdf/2612.02380v1
- categories:: cs.LG, cs.AI, cs.CL

## Abstract / Summary
When twelve frontier models from three labs agree against MMLU's answer key, the key is wrong on all 63 of those questions that experts or published sources can settle. The 142 public reward models of 17 developers err so alike that they count as 2.6 independent ones. When thirteen graders, the human vote among them, rank thirteen groups of reward models, they crown eleven different champions. Such shared errors and rankings are read as facts about the models. We show that they are made by keys, teachers and graders, and that one law joins the three. As models improve, learn from teachers or are pooled by graders, independent errors wash out and shared tilts concentrate, so the better the models, the more of what they share is made by us. Keys: by the experts' corrected key, frontier models err no more alike than the best earlier models (0.50 against 0.51). Teachers: in an experiment that assigns the teacher of 144 reward models, every LLM judge passes its errors to its students, more than a placebo with its accuracy and taste for length does and, in 28 of 30 cases, more than the real judge most like it. Graders: judges favour their own makers' models on a public leaderboard, and in our experiment no judge ranks the reward models trained on human votes above fifth of thirteen. Recusal grades each model only with the judges unrelated to it, found from the judges' own agreement without human labels. It ranks those models first and raises the rank correlation with the human order from 0.19 to 0.69. Check the key, recuse the teacher, name the grader.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.02380v1)
- [PDF](https://arxiv.org/pdf/2612.02380v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/evaluation #keyword/benchmark
