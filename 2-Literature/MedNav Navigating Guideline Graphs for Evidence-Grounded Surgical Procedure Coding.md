---
title: "MedNav: Navigating Guideline Graphs for Evidence-Grounded Surgical Procedure Coding"
source: "https://arxiv.org/html/2612.11687v1"
author: "Amir Aghdam, Shawn Bonk, Mahdi Alizadeh"
published: "2026-12-07"
created: 2026-12-09
description: "Procedure coding turns each operative note into Current Procedural Terminology (CPT) codes that determine reimbursement and compliance, so every code must follow from documented facts and obey interacting billing rules that change every year. We present MedNav, which grounds large language model (LLM) reasoning in an executable knowledge graph compiled from coding guidelines. The LLM acts as an agent that can only n…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
  - keyword/retrieval
  - keyword/evaluation
  - keyword/reasoning
  - keyword/agents
  - keyword/machine-learning
---

# MedNav: Navigating Guideline Graphs for Evidence-Grounded Surgical Procedure Coding

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.11687v1)
- published:: 2026-12-07
- updated:: 2026-12-07
- arxiv_id:: 2612.11687v1
- pdf:: https://arxiv.org/pdf/2612.11687v1
- categories:: cs.CL, cs.AI

## Abstract / Summary
Procedure coding turns each operative note into Current Procedural Terminology (CPT) codes that determine reimbursement and compliance, so every code must follow from documented facts and obey interacting billing rules that change every year. We present MedNav, which grounds large language model (LLM) reasoning in an executable knowledge graph compiled from coding guidelines. The LLM acts as an agent that can only navigate the graph through tools, quoting the note for each fact it records; a deterministic executor selects the codes, enforces every encoded rule, and asks the surgeon a targeted question wherever a deciding fact remains unresolved. A clinical workspace shows coders the navigation path as a reviewable reasoning trace and lets surgeons answer questions with one tap; the graph works with any compatible LLM without fine-tuning. On 1,965 real operative notes from Jefferson Health neurosurgery, with four open-weight models served on-premise, MedNav improves micro-F1 over retrieval augmentation by 3.9 to 25.0 points, reaching 74.6, with no NCCI, add-on, or unit-limit violations, and once an oracle answers its questions from the billed codes, its output includes every billed code for up to 71% of notes. MedNav is open source and planned for deployment at Jefferson Health.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.11687v1)
- [PDF](https://arxiv.org/pdf/2612.11687v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/retrieval #keyword/evaluation #keyword/reasoning #keyword/agents #keyword/machine-learning
