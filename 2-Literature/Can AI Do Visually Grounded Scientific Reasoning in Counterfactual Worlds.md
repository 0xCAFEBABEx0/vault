---
title: "Can AI Do Visually Grounded Scientific Reasoning in Counterfactual Worlds?"
source: "https://arxiv.org/html/2612.11521v1"
author: "Yuhong Shi, Sean Wu, Junchi Yu, Su Liu, Yupeng Chen, Linjie Li, Philip Torr, Kevin Qinghong Lin"
published: "2026-12-07"
created: 2026-12-09
description: "Most scientific discoveries begin with abduction -- identifying an anomaly and then formulating a hypothesis to explain it. Humans observe such anomalies most naturally through vision, as when the positron was discovered in a cloud-chamber photograph. However, testing whether vision-language models (VLMs) can reason in this way poses two obstacles: familiar phenomena can be explained from memorized knowledge, and ar…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/multimodal
  - keyword/reasoning
---

# Can AI Do Visually Grounded Scientific Reasoning in Counterfactual Worlds?

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.11521v1)
- published:: 2026-12-07
- updated:: 2026-12-07
- arxiv_id:: 2612.11521v1
- pdf:: https://arxiv.org/pdf/2612.11521v1
- categories:: cs.CV, cs.CL

## Abstract / Summary
Most scientific discoveries begin with abduction -- identifying an anomaly and then formulating a hypothesis to explain it. Humans observe such anomalies most naturally through vision, as when the positron was discovered in a cloud-chamber photograph. However, testing whether vision-language models (VLMs) can reason in this way poses two obstacles: familiar phenomena can be explained from memorized knowledge, and arbitrary visual anomalies are not scientifically explainable. Motivated by this, we introduce the Counterfactual Scientific Multimodal Space (COSMOS), a testbed for visually grounded scientific reasoning with 4,923 questions on 1,641 real and counterfactual images across five natural sciences. COSMOS is built by "Visual Deduction": first modifying a scientific law (e.g., letting the refractive index of water increase with wavelength), then inferring how the modified law would manifest in real-world images (a rainbow whose colors appear in reverse order), making the resulting anomalies explainable yet impossible to resolve through memorization alone. To fully diagnose VLMs' capabilities, we ask three separate questions about every image: "Anomaly" (whether the scene obeys real-world laws), "Law" (which law has changed), and "Form" (what form it has taken). Across nineteen VLMs, we find that (i) scientific reasoning in counterfactual worlds is substantially harder than in the real world, (ii) VLMs' scientific reasoning is biased toward real-world priors: most of their wrong answers on counterfactual images give the real-world answer, and (iii) VLMs struggle to recognize and accept anomalies in images. The main bottleneck lies in grounding scientific reasoning in visual perception.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.11521v1)
- [PDF](https://arxiv.org/pdf/2612.11521v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/multimodal #keyword/reasoning
