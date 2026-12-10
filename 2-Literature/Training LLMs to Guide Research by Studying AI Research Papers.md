---
title: "Training LLMs to Guide Research by Studying AI Research Papers"
source: "https://arxiv.org/html/2612.15445v1"
author: "Yuxiao Qu, David Acuna, Jan Kautz, Ruslan Salakhutdinov, Aviral Kumar"
published: "2026-12-09"
created: 2026-12-11
description: "Training language models to make progress on open-ended research problems is difficult because useful feedback is hard to predictably attribute to individual research decisions, such as proposing an idea, developing a method, or designing an experiment. Directly specifying rewards for such intermediate decisions can also become overly prescriptive, narrowing what counts as a promising strategy to make progress. In A…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/evaluation
  - keyword/machine-learning
  - keyword/research-paper
---

# Training LLMs to Guide Research by Studying AI Research Papers

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.15445v1)
- published:: 2026-12-09
- updated:: 2026-12-09
- arxiv_id:: 2612.15445v1
- pdf:: https://arxiv.org/pdf/2612.15445v1
- categories:: cs.AI, cs.CL, cs.LG

## Abstract / Summary
Training language models to make progress on open-ended research problems is difficult because useful feedback is hard to predictably attribute to individual research decisions, such as proposing an idea, developing a method, or designing an experiment. Directly specifying rewards for such intermediate decisions can also become overly prescriptive, narrowing what counts as a promising strategy to make progress. In AI research, even obtaining sufficient reliable, not noisy feedback is quite expensive. We introduce PESTO, or "Paper-Extracted Surrogate Task Optimization", an approach for improving a model's ability to provide research guidance by learning from focused research tasks from scientific papers. We decompose papers into connected decisions such as identifying literature gaps, proposing methods, designing experiments, and interpreting results, and turn them into shorter-horizon problems with criterion-level rubric rewards. Applying this construction across many papers makes individual decisions easier to evaluate while drawing supervision from a broad range of published research approaches. We train a 27B-parameter model with SFT followed by RL on tasks derived from ICML, ICLR, NeurIPS, and arXiv papers on AI/ML. Training improves performance on held-out research tasks and transfers to more open-ended settings where proposed ideas need to be implemented and evaluated. PESTO improves downstream research outcomes and shows qualitative evidence of broader exploration. In a case study, it develops an extension that improves upon the reproduced baseline of an ICML 2026 oral paper excluded from our training corpus.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.15445v1)
- [PDF](https://arxiv.org/pdf/2612.15445v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/evaluation #keyword/machine-learning #keyword/research-paper
