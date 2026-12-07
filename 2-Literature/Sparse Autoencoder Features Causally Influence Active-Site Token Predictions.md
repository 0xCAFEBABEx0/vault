---
title: "Sparse Autoencoder Features Causally Influence Active-Site Token Predictions"
source: "https://arxiv.org/html/2612.07896v1"
author: "Amartya Hatua, Ashley Nicole Babjac, Adrienne Hoarfrost"
published: "2026-12-04"
created: 2026-12-08
description: "Protein language models (PLMs) encode rich functional information, yet how this information is organized internally and whether specific features causally drive predictions remain unclear. We study enzyme-function representations in ESM-2 using layer-wise probing, sparse autoencoders (SAEs), and causal intervention. Functional information peaks at an intermediate layer rather than the final layer, suggesting that la…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
---

# Sparse Autoencoder Features Causally Influence Active-Site Token Predictions

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.07896v1)
- published:: 2026-12-04
- updated:: 2026-12-04
- arxiv_id:: 2612.07896v1
- pdf:: https://arxiv.org/pdf/2612.07896v1
- categories:: cs.LG, cs.AI, cs.CL, q-bio.BM, q-bio.QM

## Abstract / Summary
Protein language models (PLMs) encode rich functional information, yet how this information is organized internally and whether specific features causally drive predictions remain unclear. We study enzyme-function representations in ESM-2 using layer-wise probing, sparse autoencoders (SAEs), and causal intervention. Functional information peaks at an intermediate layer rather than the final layer, suggesting that layer selection matters for downstream function prediction. A TopK SAE trained on this layer recovers EC-specific features that strongly localize to annotated active sites, with active-site residues ranking in the top 5\% of feature activations in 97.1\% of cases. Ablating these features selectively degrades active-site predictions, whereas matched random controls show no comparable effect. These results identify both where functional information is most accessible in ESM-2 and which sparse features are causally involved in its predictions.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.07896v1)
- [PDF](https://arxiv.org/pdf/2612.07896v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp
