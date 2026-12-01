---
title: "When and Why Muon Wins: A Complexity-Theoretic Separation from SGD"
source: "https://arxiv.org/html/2611.41906v1"
author: "Hongyi Tao, Dingzhi Yu, Difan Zou, Lijun Zhang"
published: "2026-11-30"
created: 2026-12-02
description: "Matrix-sign optimizers such as Muon show strong empirical gains in LLM pretraining, yet a theoretical explanation for their superiority over standard Stochastic Gradient Descent (SGD) remains elusive. A fundamental barrier is that under classical Euclidean smoothness and finite variance assumptions, SGD is already minimax optimal, leaving no room for any worst-case complexity improvement. We show that a strict compl…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/machine-learning
---

# When and Why Muon Wins: A Complexity-Theoretic Separation from SGD

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2611.41906v1)
- published:: 2026-11-30
- updated:: 2026-11-30
- arxiv_id:: 2611.41906v1
- pdf:: https://arxiv.org/pdf/2611.41906v1
- categories:: cs.LG, cs.AI, cs.CL, math.OC, stat.ML

## Abstract / Summary
Matrix-sign optimizers such as Muon show strong empirical gains in LLM pretraining, yet a theoretical explanation for their superiority over standard Stochastic Gradient Descent (SGD) remains elusive. A fundamental barrier is that under classical Euclidean smoothness and finite variance assumptions, SGD is already minimax optimal, leaving no room for any worst-case complexity improvement. We show that a strict complexity separation emerges once the optimization framework aligns with the matrix structure of neural network parameters. Specifically, we study smooth matrix optimization under the operator norm, measure stationarity via the nuclear norm, and bound the covariance of stochastic gradient noise by a positive semidefinite matrix $Σ^2$. Under this formulation, we establish matching upper and lower complexity bounds for Muon without explicit dimension factors. By contrast, we prove matching upper and lower bounds for both vanilla SGD and SGD with momentum (SGDM), showing that Euclidean updates inevitably suffer dimension penalties. In particular, SGD and SGDM incur an order-$m$ slowdown in the deterministic term and an order-$mχ(Σ)$ slowdown in the stochastic term, where $m$ is the smaller matrix dimension and $χ(Σ)=m\|Σ\|_F^2/\|Σ\|_*^2\in[1,m]$ characterizes the spectral concentration of the gradient noise. Consequently, Muon achieves a provable complexity speedup over SGD and SGDM ranging from $Θ(m)$ under isotropic noise to $Θ(m^2)$ under spectrally concentrated noise. Extensive experiments across CNNs and LLMs up to 7B scale confirm that LLM layers exhibit strong spectral noise concentration, where Muon substantially accelerates pretraining, whereas CNN layers remain nearly isotropic, where the performance gap indeed vanishes. Together, we provide a rigorous th…

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2611.41906v1)
- [PDF](https://arxiv.org/pdf/2611.41906v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/machine-learning
