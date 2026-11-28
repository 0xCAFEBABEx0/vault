---
title: "Guidance as Variance Matching"
source: "https://arxiv.org/html/2611.34801v1"
author: "Ali Backour, Artem Lukoianov, Frank Permenter, Tommi Jaakkola, Justin Solomon, Vincent Sitzmann"
published: "2026-11-25"
created: 2026-11-29
description: "Guidance repels the prediction of a diffusion model away from a weaker reference prediction. It substantially improves sample quality, but its mechanism remains poorly understood. We first find that, at the scales used in practice, guidance does not improve the prediction of the posterior mean (the model's training target); it makes the prediction worse, while samples improve. Second, posterior-mean predictions have…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/multimodal
  - keyword/diffusion
  - keyword/machine-learning
---

# Guidance as Variance Matching

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2611.34801v1)
- published:: 2026-11-25
- updated:: 2026-11-25
- arxiv_id:: 2611.34801v1
- pdf:: https://arxiv.org/pdf/2611.34801v1
- categories:: cs.CV, cs.LG

## Abstract / Summary
Guidance repels the prediction of a diffusion model away from a weaker reference prediction. It substantially improves sample quality, but its mechanism remains poorly understood. We first find that, at the scales used in practice, guidance does not improve the prediction of the posterior mean (the model's training target); it makes the prediction worse, while samples improve. Second, posterior-mean predictions have less variance than the data, and we find that guidance restores it. We introduce variance-matched guidance: a closed-form rule that picks the guidance scale by matching the variance of the guided predictions to that of the data. Without tuning, it recovers the hand-picked scales of eleven widely used models across image, video, audio, motion, and world generation; to our knowledge, no previous explanation of guidance predicts them. Applied per noise level, it yields a schedule without tuned hyperparameters that users prefer to hand-crafted ones on SD 3.5 Medium. Third, we offer an interpretation of the mechanism behind guidance: each model makes a random error in predicting the posterior mean, and guidance rescales the difference of these errors into a sample with the posterior's covariance, which improves sampling. This view also suggests two new hypotheses that our experiments support: guidance can work with negative scales, and guiding a model with its own checkpoint needs a larger scale than guiding it with an independently trained model.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2611.34801v1)
- [PDF](https://arxiv.org/pdf/2611.34801v1)
- [Correction Training for Diffusion Models](https://arxiv.org/abs/2610.14136) (2026, citations: 2)
- [Information-Theoretic Classifier-Free Guidance with Adaptive Schedule Optimization](https://arxiv.org/abs/2606.24025) (2026, citations: 1)
- [The Value of Covariance Matching in Gaussian DDPMs and the Lanczos Sampler](https://arxiv.org/abs/2605.22723) (2026, citations: 2)
- [Covariance-aware sampling for Diffusion Models](https://arxiv.org/abs/2605.13910) (2026, citations: 2)
- [World Simulation with Video Foundation Models for Physical AI](https://arxiv.org/abs/2511.00062) (2025, citations: 281)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/multimodal #keyword/diffusion #keyword/machine-learning
