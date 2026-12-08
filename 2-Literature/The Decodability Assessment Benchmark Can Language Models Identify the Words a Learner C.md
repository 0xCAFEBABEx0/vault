---
title: "The Decodability Assessment Benchmark: Can Language Models Identify the Words a Learner Cannot Yet Read?"
source: "https://arxiv.org/html/2612.11601v1"
author: "Moritz Boos, Elena Mwangi, Suzin You, Maxime Lelièvre, Justin Vasselli, Tobias Murray, Eric Dodge, Oliver G. B. Garrod"
published: "2026-12-07"
created: 2026-12-09
description: "Early literacy depends on children reading text they can sound out using what they have been taught. Text like this is called decodable. It is abundant in English but scarce in Kiswahili and many other languages used in low- and middle-income countries. Generating decodable text with AI requires a model to judge, for a given learner, which words that learner can and cannot yet decode. The Decodability Assessment ben…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/evaluation
  - keyword/benchmark
---

# The Decodability Assessment Benchmark: Can Language Models Identify the Words a Learner Cannot Yet Read?

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.11601v1)
- published:: 2026-12-07
- updated:: 2026-12-07
- arxiv_id:: 2612.11601v1
- pdf:: https://arxiv.org/pdf/2612.11601v1
- categories:: cs.CL

## Abstract / Summary
Early literacy depends on children reading text they can sound out using what they have been taught. Text like this is called decodable. It is abundant in English but scarce in Kiswahili and many other languages used in low- and middle-income countries. Generating decodable text with AI requires a model to judge, for a given learner, which words that learner can and cannot yet decode. The Decodability Assessment benchmark measures this capability. Each benchmark item pairs a text with a learner's knowledge profile, and the model must list every word in the text that the learner cannot yet decode. The correct answers come from a deterministic decodability tool that encodes rules developed with foundational literacy experts, created to align with existing scope and sequence resources for each language. We evaluated models on 991 English and 1,000 Kiswahili items and report the 45 English and 49 Kiswahili models. We score models by adjusted balanced accuracy (0 = chance, 100 = perfect). The ten best cloud models score between 94.5 and 98.8 in English and between 94.2 and 96.3 in Kiswahili. Models small enough to run on a phone or tablet score at most 35.3 in English and 43.4 in Kiswahili, and most score below 15. The best cloud models are well calibrated to how many words in a text are non-decodable. Mobile and tablet models fail broadly: across difficulty levels, word lengths, and word types, they cannot reliably separate non-decodable from decodable words.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.11601v1)
- [PDF](https://arxiv.org/pdf/2612.11601v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/evaluation #keyword/benchmark
