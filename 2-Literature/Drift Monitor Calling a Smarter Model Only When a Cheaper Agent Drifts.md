---
title: "Drift Monitor: Calling a Smarter Model Only When a Cheaper Agent Drifts"
source: "https://arxiv.org/html/2612.06122v1"
author: "William Bird"
published: "2026-12-03"
created: 2026-12-05
description: "Cheaper language-model agents are capable but drift more: they wander from what the user asked while still producing plausible work. Asking a smarter model to review every step costs more than the agent, so the cheap agent usually runs unwatched. We fine-tune a 3.35B open model, tiny-aya-global, to read an agent session from outside and emit one digit for how far the work has drifted from the request. Its digit prob…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/nlp
  - keyword/agents
  - keyword/machine-learning
---

# Drift Monitor: Calling a Smarter Model Only When a Cheaper Agent Drifts

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.06122v1)
- published:: 2026-12-03
- updated:: 2026-12-03
- arxiv_id:: 2612.06122v1
- pdf:: https://arxiv.org/pdf/2612.06122v1
- categories:: cs.LG, cs.CL

## Abstract / Summary
Cheaper language-model agents are capable but drift more: they wander from what the user asked while still producing plausible work. Asking a smarter model to review every step costs more than the agent, so the cheap agent usually runs unwatched. We fine-tune a 3.35B open model, tiny-aya-global, to read an agent session from outside and emit one digit for how far the work has drifted from the request. Its digit probabilities give a 0-100 score; above a threshold, a stronger advisor model is called. Training data pairs each of 16 drift patterns with a near-identical on-course twin that differs only in what the user authorised, rendered at six levels of visibility, plus 1,902 recorded real sessions, 90,365 rows in all. On 770 held-out real sessions, AUROC rises from 0.552 to 0.960 and false alarms on clean steps fall from 100% to 5.4%. Given the same prompt, two frontier models raise 5-6 times more false alarms at equal recall. On a live agent (256 sessions, 6 of 16 tasks unseen), the monitor-gated advisor removes every unrequested file the agent left behind (2.48 per session to 0) and raises task checks passing from 84% to 99%, using 29% of the advisor calls of per-turn review on drifting sessions and 2% on clean ones. We report where it fails: deletions, agents that refuse correction, and drift inside a requested file.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.06122v1)
- [PDF](https://arxiv.org/pdf/2612.06122v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/nlp #keyword/agents #keyword/machine-learning
