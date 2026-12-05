---
title: "Waiting for Gödel: Do Self-Improving Agents Improve at Improving?"
source: "https://arxiv.org/html/2612.06167v1"
author: "Anja Surina, Thomas Foster, Louis Kirsch, Edward Hughes"
published: "2026-12-03"
created: 2026-12-06
description: "Recursive self-improvement (RSI) is a feedback loop in which improvements to a system also make it better at producing further improvements. As AI models contribute to the research and engineering behind their successors, measuring the strength of this feedback becomes increasingly important. Attempting to detect RSI by looking for accelerating benchmark performance can be misleading - benchmark improvements do not…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/evaluation
  - keyword/benchmark
  - keyword/agents
---

# Waiting for Gödel: Do Self-Improving Agents Improve at Improving?

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.06167v1)
- published:: 2026-12-03
- updated:: 2026-12-03
- arxiv_id:: 2612.06167v1
- pdf:: https://arxiv.org/pdf/2612.06167v1
- categories:: cs.AI

## Abstract / Summary
Recursive self-improvement (RSI) is a feedback loop in which improvements to a system also make it better at producing further improvements. As AI models contribute to the research and engineering behind their successors, measuring the strength of this feedback becomes increasingly important. Attempting to detect RSI by looking for accelerating benchmark performance can be misleading - benchmark improvements do not necessarily isolate changes in a system's ability to produce further improvements. We distinguish two roles of a self-improving agent: the editor making a modification and the target being modified. By comparing initial and self-modified agents as editors of the same targets, we can quantify a model's capability to recursively self-improve. We apply our evaluation method to the self-modification of agent harnesses across five models and three benchmarks. Our results show that self-modification improves validation task performance across all models, but evolved editors do not consistently produce better edits than their initial counterparts, even with explicit selection for editor advantage. They do, however, generate fewer tokens per edit. We revisit apparently conflicting evidence from prior work and find that a simple prompt change substantially narrows the reported advantage of evolved editors. By isolating changes in improving ability, our methodology can inform efforts to understand and steer recursive self-improvement.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.06167v1)
- [PDF](https://arxiv.org/pdf/2612.06167v1)
- [Language Models Can Rewrite Their Own Weights](https://arxiv.org/abs/2611.21885) (2026, citations: 8)
- [h1: A Taste of the Bitter Lesson in Automated Theorem Proving](https://arxiv.org/abs/2610.35962) (2026, citations: 3)
- [Harness^2: Recursive Agent Harnessing for an Open World](https://arxiv.org/abs/2610.14224) (2026, citations: 17)
- [EvalResearchBench: Can AI Agents Build Their Own Feedback for Recursive Self-Improvement?](https://arxiv.org/abs/2610.04184) (2026, citations: 2)
- [How Much of a Harness Does a Strong Agent Need for Autonomous ML Engineering?](https://arxiv.org/abs/2609.40303) (2026, citations: 6)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/evaluation #keyword/benchmark #keyword/agents
