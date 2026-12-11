---
title: "ASSAY: Testing Harness Edits Where the Agent Fails"
source: "https://arxiv.org/html/2612.17171v1"
author: "Yang Meng, Jiachun Li, Qizheng Zhang, Zhenya Liu, Zhuokai Zhao, Yuxin Chen"
published: "2026-12-10"
created: 2026-12-12
description: "Automatic harness evolution improves LLM agents by editing the prompts, tools, memory, and control logic around a frozen model. Each round uses failed trajectories to guide edits and tests whether those edits help, but trajectory outcomes serve neither step well. An outcome does not say where the run went wrong, since it arrives only at the end of the episode; nor does a pass say the edit helped, since a rerun may s…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/retrieval
  - keyword/evaluation
  - keyword/agents
---

# ASSAY: Testing Harness Edits Where the Agent Fails

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.17171v1)
- published:: 2026-12-10
- updated:: 2026-12-10
- arxiv_id:: 2612.17171v1
- pdf:: https://arxiv.org/pdf/2612.17171v1
- categories:: cs.LG, cs.AI, cs.CL

## Abstract / Summary
Automatic harness evolution improves LLM agents by editing the prompts, tools, memory, and control logic around a frozen model. Each round uses failed trajectories to guide edits and tests whether those edits help, but trajectory outcomes serve neither step well. An outcome does not say where the run went wrong, since it arrives only at the end of the episode; nor does a pass say the edit helped, since a rerun may succeed with the original harness or along a path where the edit never activates. We introduce ASSAY, which treats each candidate edit as a hypothesis about what would happen if the harness intervened at a particular execution state. ASSAY organizes trajectories into a prefix tree to identify states where successful and failed runs diverge. It then branches from the same state and conducts paired counterfactual runs with and without the edit. Finally, a sequential test repeats these paired runs on held-out states unseen during proposal generation and keeps the edit only if it still helps. Across WebShop, ScienceWorld, AppWorld, and GAIA2 with Qwen3.8-27B and DeepSeek V4.1-Flash, ASSAY achieves the highest test score among the evolution methods in all eight settings we evaluate, on average 5.6 points above the strongest baseline under the same rollout budget.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.17171v1)
- [PDF](https://arxiv.org/pdf/2612.17171v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/retrieval #keyword/evaluation #keyword/agents
