---
title: "Heimdal: A PII Masking Model That Outperforms OpenAI's Privacy Filter and GLiNER2"
source: "https://arxiv.org/html/2612.13614v1"
author: "Umair Mehmood Imam"
published: "2026-12-08"
created: 2026-12-10
description: "We present Bineric Heimdal, a model that masks personal data (PII) in text before it reaches any LLM, and puts the real values back in the answer, in 25 European languages. On REDACT, a third-party benchmark, in its 13 European languages, Heimdal leaves 7.9% of personal-data characters visible, against 12.9% for GLiNER2 and 16.0% for OpenAI privacy-filter, and it is the lowest of all six models we tested in every on…"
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

# Heimdal: A PII Masking Model That Outperforms OpenAI's Privacy Filter and GLiNER2

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.13614v1)
- published:: 2026-12-08
- updated:: 2026-12-08
- arxiv_id:: 2612.13614v1
- pdf:: https://arxiv.org/pdf/2612.13614v1
- categories:: cs.CL, cs.CR

## Abstract / Summary
We present Bineric Heimdal, a model that masks personal data (PII) in text before it reaches any LLM, and puts the real values back in the answer, in 25 European languages. On REDACT, a third-party benchmark, in its 13 European languages, Heimdal leaves 7.9% of personal-data characters visible, against 12.9% for GLiNER2 and 16.0% for OpenAI privacy-filter, and it is the lowest of all six models we tested in every one of the 13 languages. On every benchmark we used, it leaks less than GLiNER2 and at most half as much as OpenAI privacy-filter, including on Gretel multilingual and on nor-check, a new Norwegian benchmark. It is not best everywhere: bardsai v3 wins on Gretel English, its own training distribution, and all benchmarks are synthetic. We describe a fair evaluation protocol, report paired confidence intervals, and show where Heimdal still loses.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.13614v1)
- [PDF](https://arxiv.org/pdf/2612.13614v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/evaluation #keyword/benchmark #keyword/machine-learning
