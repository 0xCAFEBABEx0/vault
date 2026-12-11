---
title: "When Can One Medical Term Stand for Another?Sense and Substitution in a Language Model Audit of WHO-MeSH Pairs"
source: "https://arxiv.org/html/2612.17121v1"
author: "Ruiqi Liu, Yanlan Kang, William Cheng-Chung Chu"
published: "2026-12-10"
created: 2026-12-12
description: "Whether one medical term can stand for another depends on the reading a passage supports. We formalize substitution on a specified reading, distinguish ontological collapse (conflating referents) from qualification erasure (dropping source conditions), and show how one exact link expands reachability in a terminology graph. We audit seven language-model checkpoints on links between the World Health Organization's tr…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
---

# When Can One Medical Term Stand for Another?Sense and Substitution in a Language Model Audit of WHO-MeSH Pairs

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.17121v1)
- published:: 2026-12-10
- updated:: 2026-12-10
- arxiv_id:: 2612.17121v1
- pdf:: https://arxiv.org/pdf/2612.17121v1
- categories:: cs.CL, cs.AI

## Abstract / Summary
Whether one medical term can stand for another depends on the reading a passage supports. We formalize substitution on a specified reading, distinguish ontological collapse (conflating referents) from qualification erasure (dropping source conditions), and show how one exact link expands reachability in a terminology graph. We audit seven language-model checkpoints on links between the World Health Organization's traditional Chinese medicine terminology and Medical Subject Headings (MeSH). Of 117 held-out pairs across 41 concept families, 18 carry labels agreed on by two authors and 99 retain rule-derived labels. Exact name or alias matching recovers all 41 reference-positive pairs in the cross-lingual protocol and 40 in English, with no reference-negative matches in either. Yet rankings remain sensitive to wording. With source input and backend fixed, switching only the candidate sentence frame from Chinese to English raises Mistral-7B-Instruct's ROC AUC from 51.7% to 70.1%, while a linear readout of the shared pre-candidate states remains at 82.5%. At development-fitted Youden cutoffs in the original protocol, false acceptance exceeds false rejection at all seven checkpoints, with four point-wise 95% family-bootstrap intervals for the difference excluding zero. Even a stricter cutoff for Qwen2.5B-Qwen14B Base admits a substitution that narrows allergic rhinitis to its seasonal subtype. Editors should record the intended sense and the passage that licenses each substitution.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.17121v1)
- [PDF](https://arxiv.org/pdf/2612.17121v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp
