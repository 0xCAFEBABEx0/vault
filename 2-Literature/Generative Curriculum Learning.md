---
title: "Generative Curriculum Learning"
source: "https://arxiv.org/html/2612.04319v1"
author: "Animesh Jha, Karthik Mohan, Haakon Mongstad, Maximilian Böther, Ties Robroek, Ari S. Morcos, David J. Schwab, Matthew L Leavitt, Pratyush Maini"
published: "2026-12-02"
created: 2026-12-04
description: "Curriculum learning, training on data in a defined order rather than at random, has been frustratingly inconsistent for LLM pretraining despite its intuitive appeal, success in reinforcement learning, and ubiquity in human and animal learning environments. We start by implementing representative curriculum methods to confirm the inconsistency. We find, for example, that a method that helps by 6 percentage points (pp…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/machine-learning
---

# Generative Curriculum Learning

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.04319v1)
- published:: 2026-12-02
- updated:: 2026-12-02
- arxiv_id:: 2612.04319v1
- pdf:: https://arxiv.org/pdf/2612.04319v1
- categories:: cs.LG, cs.CL

## Abstract / Summary
Curriculum learning, training on data in a defined order rather than at random, has been frustratingly inconsistent for LLM pretraining despite its intuitive appeal, success in reinforcement learning, and ubiquity in human and animal learning environments. We start by implementing representative curriculum methods to confirm the inconsistency. We find, for example, that a method that helps by 6 percentage points (pp) on one corpus hurts by the same amount on another, and only uniform sampling is robust to the choice of corpus. This leads us to identify a shortcoming of existing curriculum methods: they take the corpus as given and impose an order over it. We argue that this puts the cart before the horse. An arbitrary corpus that was never designed to be progressive may not contain the material a model needs at each stage or the signals required to create a curriculum. We sidestep this problem by turning to synthetic data, which allows us to write the curriculum directly into the data. We define this as generative curriculum learning. In generative curriculum learning, we specify a progression of stages first, and then generate the data for each stage. We demonstrate its efficacy first in math, in which we rewrite math problems using a curriculum of grade level difficulty for grades 1 through 7. Training in grade order beats uniform sampling of the same data by 3-6 pp on GSM8K and MATH-500 pass@8 at both 0.6B and 1.7B parameters. We find that this holds across domains, from mathematics to code. Our results suggest that generating data with an explicitly designed progression is a promising, underexplored axis for curriculum research in LLM pretraining.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.04319v1)
- [PDF](https://arxiv.org/pdf/2612.04319v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/machine-learning
