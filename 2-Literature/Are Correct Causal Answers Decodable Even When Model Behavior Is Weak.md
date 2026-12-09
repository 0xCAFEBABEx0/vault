---
title: "Are Correct Causal Answers Decodable Even When Model Behavior Is Weak?"
source: "https://arxiv.org/html/2612.13667v1"
author: "Mina Mikhael"
published: "2026-12-08"
created: 2026-12-10
description: "Does a language model contain a representation of the correct answer to a causal question even when it does not give that answer? Studies have shown that the hidden states of a model encode information that the model does not necessarily output. We test this gap on the Corr2Cause benchmark for two instruction-tuned models, by comparing what linear probes can recover from the hidden states against the models' own ans…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/evaluation
  - keyword/benchmark
  - keyword/machine-learning
---

# Are Correct Causal Answers Decodable Even When Model Behavior Is Weak?

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.13667v1)
- published:: 2026-12-08
- updated:: 2026-12-08
- arxiv_id:: 2612.13667v1
- pdf:: https://arxiv.org/pdf/2612.13667v1
- categories:: cs.LG, cs.CL

## Abstract / Summary
Does a language model contain a representation of the correct answer to a causal question even when it does not give that answer? Studies have shown that the hidden states of a model encode information that the model does not necessarily output. We test this gap on the Corr2Cause benchmark for two instruction-tuned models, by comparing what linear probes can recover from the hidden states against the models' own answers. From each model's final layer, we extract one hidden state after the premise, the hypothesis, and at the last token of the prompt. A linear probe is trained on 4,000 balanced training examples to predict the label. On the test set, hypothesis-end balanced accuracy is 91.2% for Llama-3.1-8B-Instruct and 88.3% for Qwen2.5-7B-Instruct. Both results exceed the performance of the models' behavioral answers. Llama itself predicts No for every test item (50.0% balanced accuracy), providing a dissociation between the behavior and the representation. This is also seen with Qwen, as its answers are near chance (53%, 95% interval 50.6-55.4%). These findings show that the answer is available to a linear decoder in both models, even when it is not reflected in their answers.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.13667v1)
- [PDF](https://arxiv.org/pdf/2612.13667v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/evaluation #keyword/benchmark #keyword/machine-learning
