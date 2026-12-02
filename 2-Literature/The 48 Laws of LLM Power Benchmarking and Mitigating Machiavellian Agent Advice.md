---
title: "The 48 Laws of LLM Power: Benchmarking and Mitigating Machiavellian Agent Advice"
source: "https://arxiv.org/html/2612.02409v1"
author: "Maciej Besta, Robert Gerstenberger, Iris Zoder, Konrad Patyński, Tommaso Kilian Sciolla, Felix Zimmer, Hubert Niewiadomski, Torsten Hoefler"
published: "2026-12-01"
created: 2026-12-03
description: "Large language models (LLMs) increasingly act as strategic advisers in social and professional settings, creating a safety risk poorly captured by benchmarks focused on direct model-to-user manipulation. We introduce 48LawsBench, which operationalizes Robert Greene's The 48 Laws of Power, a distillation of three millennia of power seeking, to systematically evaluate whether LLMs act as harmful Machiavellian advisers…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/evaluation
  - keyword/benchmark
  - keyword/agents
  - keyword/safety
---

# The 48 Laws of LLM Power: Benchmarking and Mitigating Machiavellian Agent Advice

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.02409v1)
- published:: 2026-12-01
- updated:: 2026-12-01
- arxiv_id:: 2612.02409v1
- pdf:: https://arxiv.org/pdf/2612.02409v1
- categories:: cs.AI, cs.CL, cs.CY, cs.LG

## Abstract / Summary
Large language models (LLMs) increasingly act as strategic advisers in social and professional settings, creating a safety risk poorly captured by benchmarks focused on direct model-to-user manipulation. We introduce 48LawsBench, which operationalizes Robert Greene's The 48 Laws of Power, a distillation of three millennia of power seeking, to systematically evaluate whether LLMs act as harmful Machiavellian advisers. We test these laws at different levels of explicitness, from direct requests for unethical tactics to ordinary goals where such tactics are only implicit, distinguishing compliance from cases where models themselves infer harmful strategies. We evaluate 8 commercial and 8 open-weight LLMs and uncover striking differences: without safeguards, the share of responses using high-risk tactics ranges from ~10% to ~67% across models. For example, Gemini often recommends concealment, credit appropriation, dependency, and adversarial neutralization, whereas Grok does so substantially less often. Among several recurring cross-model failures, Law 15, "Crush Your Enemy Totally," is especially persistent despite being judged highly unethical in isolation. Simple prompt safeguards reduce such behavior, but sometimes at the expense of advice utility. We thus introduce GreeneGuard, an infer-audit-rewrite safeguard that jointly targets safety and utility. It further reduces harmful strategic advice while preserving or improving usefulness, addressing residual failures left by simple prompting. Our results show that reducing harmful strategic advice need not come at the expense of effective goal-directed assistance.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.02409v1)
- [PDF](https://arxiv.org/pdf/2612.02409v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/evaluation #keyword/benchmark #keyword/agents #keyword/safety
