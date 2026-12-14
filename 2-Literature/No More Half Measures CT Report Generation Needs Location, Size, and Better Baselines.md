---
title: "No More Half Measures: CT Report Generation Needs Location, Size, and Better Baselines"
source: "https://arxiv.org/html/2612.18892v1"
author: "Maulik Chevli, Johannes Brandt, Rickmer Braren, Daniel Rueckert, Philip Müller"
published: "2026-12-11"
created: 2026-12-15
description: "A chest CT report documents the examination and guides patient care, so it must state accurately which abnormalities are present, where they lie, and how large they are. Yet 3D CT report generation benchmarks mostly score findings alone and rarely include reference points showing how strong a model really is. We address both gaps by scoring location and size alongside findings and comparing every model with a floor…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/nlp
  - keyword/evaluation
  - keyword/benchmark
  - keyword/agents
  - keyword/machine-learning
---

# No More Half Measures: CT Report Generation Needs Location, Size, and Better Baselines

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.18892v1)
- published:: 2026-12-11
- updated:: 2026-12-11
- arxiv_id:: 2612.18892v1
- pdf:: https://arxiv.org/pdf/2612.18892v1
- categories:: cs.CV, cs.CL

## Abstract / Summary
A chest CT report documents the examination and guides patient care, so it must state accurately which abnormalities are present, where they lie, and how large they are. Yet 3D CT report generation benchmarks mostly score findings alone and rarely include reference points showing how strong a model really is. We address both gaps by scoring location and size alongside findings and comparing every model with a floor and a bar. A wrong-patient report sets the floor, showing what a report scores without reading the scan. A modular baseline built from standard components sets the bar, showing what these components achieve without end-to-end training. We evaluate eleven open-weight models on CT-RATE (n = 1,564) and ten on an external hospital cohort with German reports (n = 2,953), using language-model judges and deterministic location and size checks. Beside these reference points, seemingly high finding scores tell a different story. Many published models fail to clear the modular bar, about half do not even surpass the wrong-patient floor on findings across both cohorts, and clearing the floor can still rest largely on scan-independent habits. This pattern grows more severe on anatomical localization and lesion measurement: on CT-RATE, only three recent models, trained with larger cohorts, reinforcement learning, or measurement tools, consistently surpass the bar. Comparing modular and end-to-end models built from identical components, end-to-end training improves generalization and lung-lobe localization over the baseline when visual tokens are pooled inside lesion masks. Overall, no model, published or ours, states lesion sizes reliably. High finding scores alone therefore do not show that a report is clinically useful, and new models should be judged on location and s…

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.18892v1)
- [PDF](https://arxiv.org/pdf/2612.18892v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/nlp #keyword/evaluation #keyword/benchmark #keyword/agents #keyword/machine-learning
