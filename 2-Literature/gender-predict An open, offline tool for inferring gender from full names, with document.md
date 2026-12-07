---
title: "gender-predict: An open, offline tool for inferring gender from full names, with documented error across 40 countries"
source: "https://arxiv.org/html/2612.07866v1"
author: "Guglielmo Pescatore, Greta Iapalucci"
published: "2026-12-04"
created: 2026-12-08
description: "Research on gender inequality often relies on data that record names but not gender, which must then be inferred. The tools available are commercial services, open dictionaries of given names and large language models; each has limitations of cost, coverage, confidentiality or reproducibility, and their error is seldom documented in the detail that an analysis needs. We present gender-predict, an open tool that infe…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/retrieval
  - keyword/evaluation
  - keyword/benchmark
  - keyword/agents
---

# gender-predict: An open, offline tool for inferring gender from full names, with documented error across 40 countries

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.07866v1)
- published:: 2026-12-04
- updated:: 2026-12-04
- arxiv_id:: 2612.07866v1
- pdf:: https://arxiv.org/pdf/2612.07866v1
- categories:: cs.CL

## Abstract / Summary
Research on gender inequality often relies on data that record names but not gender, which must then be inferred. The tools available are commercial services, open dictionaries of given names and large language models; each has limitations of cost, coverage, confidentiality or reproducibility, and their error is seldom documented in the detail that an analysis needs. We present gender-predict, an open tool that infers a binary gender label from a person's full name with a small character-level neural network, runs offline on a personal computer and is distributed with a fixed, versioned model. We evaluated it on a gold standard of 97,273 persons from 40 countries built from Wikidata and validated by hand on a sample, on public registers of Italy, France and Brazil, and on published benchmarks, alongside two dictionaries, a commercial service and five language models. On the gold standard the error is 2.8% (1.3% in 25 Western countries, 5.7% in the other 15), and 0.6% on Italian municipal administrators. This is in the range of a leading commercial service and of the best local language model, and below the dictionaries. Two hosted language models are more accurate, by 0.5 and 1.2 points, but not significantly so for persons without a Wikipedia page, which is consistent with their partly recognising known persons. The family name reduces the error by about 30%, mainly because it indicates the language in which to read the given name. Errors concentrate on rare and ambiguous names and on East Asian names, and on the gold standard women are classified as men about twice as often as the reverse; we show how this biases an estimated share of women and when a correction by error rates helps. The tool, the gold standard and the answers of the systems compared on it are openly…

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.07866v1)
- [PDF](https://arxiv.org/pdf/2612.07866v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/retrieval #keyword/evaluation #keyword/benchmark #keyword/agents
