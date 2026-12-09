---
title: "The Mismeasure of Toxicity: Most Published Scores Cannot Be Identified, Reproduced, or Validated"
source: "https://arxiv.org/html/2612.13623v1"
author: "David Hartmann, Anna Ricarda Luther, LK Seiling, Dimitri Staufer, Manuel Tonneau, Jan Batzner"
published: "2026-12-08"
created: 2026-12-10
description: "Researchers increasingly use automated toxicity scores from Perspective API, moderation endpoints, guard models, open classifiers, and LLM judges to evaluate language models and measure harmful speech. Each score depends on a tool, its version, and its configuration, yet published studies mostly present scores as a property of the text. As Perspective shuts down at the end of 2026 and researchers move to other instr…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/evaluation
  - keyword/research-paper
---

# The Mismeasure of Toxicity: Most Published Scores Cannot Be Identified, Reproduced, or Validated

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.13623v1)
- published:: 2026-12-08
- updated:: 2026-12-08
- arxiv_id:: 2612.13623v1
- pdf:: https://arxiv.org/pdf/2612.13623v1
- categories:: cs.CL, cs.CY

## Abstract / Summary
Researchers increasingly use automated toxicity scores from Perspective API, moderation endpoints, guard models, open classifiers, and LLM judges to evaluate language models and measure harmful speech. Each score depends on a tool, its version, and its configuration, yet published studies mostly present scores as a property of the text. As Perspective shuts down at the end of 2026 and researchers move to other instruments, we ask under which conditions published results can still be validated. We argue that a score must be identifiable (named at the version, checkpoint, or query date) and reproducible (obtainable again, or archived with its text) before its validity can be assessed. We test these conditions in three studies. First, a census of 8,215 papers with 21,729 instrument uses shows that only 11.3% of uses are identifiable and 6.8% also report the configuration needed to reproduce them; excluding in-house models, only 24% are identifiable. Second, rescoring 52 datasets with archived scores shows that proprietary instruments drift without having a version (Perspective's German scores fell by 0.32 since 2024) and that instruments hardly separate the constructs they claim to measure. Third, a survey of 177 authors shows that most recorded instrument versions but did not report them, only 37% can still reproduce their own measurements, 53% assume scores from the same instrument are comparable over time, and 23% knew of Perspective's shutdown. These findings inform ToxTrace, a reporting schema that links every score to its instrument, version or query date, configuration, and construct, and converts to existing evaluation metadata formats. We release 386 million scores on 17 million texts from 520 datasets in this schema. We discuss the results in light of AI evaluat…

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.13623v1)
- [PDF](https://arxiv.org/pdf/2612.13623v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/evaluation #keyword/research-paper
