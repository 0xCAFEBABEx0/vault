---
title: "Training with Honeypots: Reshaping How LLMs Fail Under Adversarial Attacks"
source: "https://arxiv.org/html/2611.37917v1"
author: "Samuel Simko, Punya Syon Pandey, Zhijing Jin, Bernhard Schölkopf"
published: "2026-11-27"
created: 2026-12-01
description: "Automated red-teaming of Large Language Models (LLMs) commonly relies on attack success rates (ASR) as a proxy for real-world harm, implicitly assuming that judge-detected violations correspond to actionable risk. In practice, safety judges are imperfect, and outputs that satisfy automated criteria for harm can vary widely in their operational usefulness. In this work, we investigate whether model failure modes can…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/evaluation
  - keyword/safety
  - keyword/machine-learning
---

# Training with Honeypots: Reshaping How LLMs Fail Under Adversarial Attacks

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2611.37917v1)
- published:: 2026-11-27
- updated:: 2026-11-27
- arxiv_id:: 2611.37917v1
- pdf:: https://arxiv.org/pdf/2611.37917v1
- categories:: cs.CL, cs.AI, cs.LG

## Abstract / Summary
Automated red-teaming of Large Language Models (LLMs) commonly relies on attack success rates (ASR) as a proxy for real-world harm, implicitly assuming that judge-detected violations correspond to actionable risk. In practice, safety judges are imperfect, and outputs that satisfy automated criteria for harm can vary widely in their operational usefulness. In this work, we investigate whether model failure modes can be reshaped so that, when defenses fail, they preferentially produce reduced-actionability outputs rather than highly actionable harm. Inspired by honeypots in computer security, we construct responses that are frequently flagged as harmful by automated judges yet provide limited real-world operational value, and treat them as hard negatives in the safety training pipeline. Our findings show that shaping how models fail under attack can improve overall safety by reducing both the real-world impact and the frequency of harmful failures, and serves as a practical complement to ASR-based evaluations. Our code is available at https://github.com/samuelsimko/training_with_honeypots.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2611.37917v1)
- [PDF](https://arxiv.org/pdf/2611.37917v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/evaluation #keyword/safety #keyword/machine-learning
