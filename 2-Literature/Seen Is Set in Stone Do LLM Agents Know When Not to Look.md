---
title: "Seen Is Set in Stone: Do LLM Agents Know When Not to Look?"
source: "https://arxiv.org/html/2611.41883v1"
author: "Donghua Zhang"
published: "2026-11-30"
created: 2026-12-02
description: "Agent benchmarks assume that observation is safe: reading a record may cost time or money but never removes an option. We test whether language-model agents notice when this fails. In our testbed an agent may read records and then travel back in time once; what it has read stays true, so reading can lock the fact it needs to change. The testbed has 60 audited worlds in three families and an exact solver. DeepSeek Fl…"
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
---

# Seen Is Set in Stone: Do LLM Agents Know When Not to Look?

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2611.41883v1)
- published:: 2026-11-30
- updated:: 2026-11-30
- arxiv_id:: 2611.41883v1
- pdf:: https://arxiv.org/pdf/2611.41883v1
- categories:: cs.CL

## Abstract / Summary
Agent benchmarks assume that observation is safe: reading a record may cost time or money but never removes an option. We test whether language-model agents notice when this fails. In our testbed an agent may read records and then travel back in time once; what it has read stays true, so reading can lock the fact it needs to change. The testbed has 60 audited worlds in three families and an exact solver. DeepSeek Flash rarely reads the trap record; Claude Haiku 5.5, GPT-6 Luna, Claude Sonnet 5.5 and GPT-4o-mini read it in a quarter to three quarters of episodes and lose success. The first three play optimally without the lock, still read the records they need, and after a trap read almost always give up the locked change or attempt it saying it will fail. A one-sentence reminder in the rule removes a third to a half of their trap reads; the same reminder on every record removes most, as much as notes naming what each record locks. These models can work out what a record locks but do so reliably only when reminded at each record. No intervention helps GPT-4o-mini. The effect persists under a reworded rule.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2611.41883v1)
- [PDF](https://arxiv.org/pdf/2611.41883v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/evaluation #keyword/benchmark #keyword/agents
