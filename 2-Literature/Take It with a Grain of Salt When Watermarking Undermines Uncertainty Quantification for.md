---
title: "Take It with a Grain of Salt: When Watermarking Undermines Uncertainty Quantification for LLMs"
source: "https://arxiv.org/html/2612.06243v1"
author: "Mohit Singh Chauhan, Dylan Bouchard"
published: "2026-12-03"
created: 2026-12-05
description: "Uncertainty quantification (UQ) methods detect hallucinations by assigning each LLM response a confidence score based on its token probabilities, self-consistency among sampled responses, or the model's self-assessment. Regulation increasingly requires watermarking of LLM-generated text, which changes how the model selects tokens and thereby alters the signals that UQ methods rely on. We evaluate UQ on watermarked L…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/evaluation
---

# Take It with a Grain of Salt: When Watermarking Undermines Uncertainty Quantification for LLMs

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.06243v1)
- published:: 2026-12-03
- updated:: 2026-12-03
- arxiv_id:: 2612.06243v1
- pdf:: https://arxiv.org/pdf/2612.06243v1
- categories:: cs.CL, cs.AI, cs.LG

## Abstract / Summary
Uncertainty quantification (UQ) methods detect hallucinations by assigning each LLM response a confidence score based on its token probabilities, self-consistency among sampled responses, or the model's self-assessment. Regulation increasingly requires watermarking of LLM-generated text, which changes how the model selects tokens and thereby alters the signals that UQ methods rely on. We evaluate UQ on watermarked LLMs and find that its performance can drop considerably when confidence scores are computed from watermarked token probabilities or from repeated generations that share the same watermark key, two settings that users of commercial APIs may face. Under SynthID and GumbelSoft, mean AUROC over models and datasets decreases by 0.05--0.09 for token-probability-based scorers and by 0.10--0.15 for self-consistency scorers. To recover the performance of self-consistency scorers, the conventional approach when token probabilities are unavailable, we propose \emph{echoed-salt generation}, a black-box method that prompts the model to begin each sampled response with a distinct random string and discards the string before scoring. Across four watermarking schemes, five open-weight LLMs and four short-form datasets, echoed-salt generation restores the AUROC of self-consistency scorers to within 0.01 of standard sampling without a watermark and recovers most of the lost AUROC on two commercial LLMs.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.06243v1)
- [PDF](https://arxiv.org/pdf/2612.06243v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/evaluation
