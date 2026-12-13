---
title: "On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models"
source: "https://arxiv.org/html/2612.17319v1"
author: "Tommaso Green, Ava Batchkala, Henry Conklin, Seraphina Goldfarb-Tarrant"
published: "2026-12-10"
created: 2026-12-14
description: "On-policy self-distillation (OPSD) is a post-training technique in which a model teaches itself by distilling from a copy which is granted privileged context, such as the ground-truth answer to the task. It has been reported to match or outperform reinforcement learning with verifiable rewards, such as GRPO, while producing much shorter reasoning. However, on some tasks OPSD cuts reasoning so aggressively that accur…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/nlp
  - keyword/reasoning
  - keyword/safety
  - keyword/machine-learning
---

# On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.17319v1)
- published:: 2026-12-10
- updated:: 2026-12-10
- arxiv_id:: 2612.17319v1
- pdf:: https://arxiv.org/pdf/2612.17319v1
- categories:: cs.LG, cs.AI, cs.CL

## Abstract / Summary
On-policy self-distillation (OPSD) is a post-training technique in which a model teaches itself by distilling from a copy which is granted privileged context, such as the ground-truth answer to the task. It has been reported to match or outperform reinforcement learning with verifiable rewards, such as GRPO, while producing much shorter reasoning. However, on some tasks OPSD cuts reasoning so aggressively that accuracy drops sharply, a phenomenon called thinking collapse. Using the framework of usable, or $\mathcal{V}$-, information, we find that the longer and more relevant to the answer the privileged context is, the more the student shortens its reasoning. Yet this shortening turns into collapse when the privileged context is a model-generated rollout for the task, most strongly the model's own. To explain why, we draw on a classic distinction from cognitive neuroscience between slow, deliberate thinking (controlled) and fast, practised responses (automatic). Like repeated practice, OPSD can make reasoning automatic: the model gains little usable information about the correct answer from its reasoning. Such automatic reasoning no longer matches its effort to the task: it cuts most where the model reasoned longest before training, leading to performance degradation as task difficulty increases, even outside the training domain. We additionally uncover a previously undocumented failure mode of OPSD: students inherit the teacher's trust in context, which makes them easier to misalign when that context is malicious, a risk for robustness and safety. Thinking collapse is thus practice-driven automatisation rather than a training fault.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.17319v1)
- [PDF](https://arxiv.org/pdf/2612.17319v1)
- [Diagnosing and Mitigating Thinking Collapse in On-Policy Self-Distillation](https://arxiv.org/abs/2607.10805) (2026, citations: 14)
- [Rethinking On-Policy Self-Distillation for Thinking Models](https://arxiv.org/abs/2607.05184) (2026, citations: 66)
- [On-Policy Self-Distillation with Sampled Demonstrations Reduces Output Diversity](https://arxiv.org/abs/2606.26091) (2026, citations: 15)
- [Reasoning Shift: How Context Silently Shortens LLM Reasoning](https://arxiv.org/abs/2604.01161) (2026, citations: 9)
- [Why Does Self-Distillation (Sometimes) Degrade the Reasoning Capability of LLMs?](https://arxiv.org/abs/2603.24472) (2026, citations: 118)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/nlp #keyword/reasoning #keyword/safety #keyword/machine-learning
