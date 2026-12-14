---
title: "Keep the Receipts: A Justification Ledger Helps Open LLMs Approach Frontier Performance on Dialogue Revision"
source: "https://arxiv.org/html/2612.18963v1"
author: "Sanjay Raghavendra, Zefang Liu, Kushal Chawla, Sangwoo Cho, Shi-Xiong Zhang, Sambit Sahu"
published: "2026-12-11"
created: 2026-12-15
description: "Users change their minds. If a user moves a bus trip from March 3 to March 5, an assistant must update the bus, drop or update the hotel check-in and the concert date that copied the old date, keep everything else, and stay correct if the user later brings the original date back. We introduce SGD-RA (Schema-Guided Dialogue, revision-augmented), 1,065 such revisions built from the Schema-Guided Dialogue dataset, whos…"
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

# Keep the Receipts: A Justification Ledger Helps Open LLMs Approach Frontier Performance on Dialogue Revision

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.18963v1)
- published:: 2026-12-11
- updated:: 2026-12-11
- arxiv_id:: 2612.18963v1
- pdf:: https://arxiv.org/pdf/2612.18963v1
- categories:: cs.CL

## Abstract / Summary
Users change their minds. If a user moves a bus trip from March 3 to March 5, an assistant must update the bus, drop or update the hotel check-in and the concert date that copied the old date, keep everything else, and stay correct if the user later brings the original date back. We introduce SGD-RA (Schema-Guided Dialogue, revision-augmented), 1,065 such revisions built from the Schema-Guided Dialogue dataset, whose gold states a symbolic operator computes, and we score every turn with every-turn joint goal accuracy (JGA). Out of the box, Opus-4.6 and Sonnet-4.5 find the changed value in 74-81% of test items but return the right state in only 9-11%. We split the work: a large language model (LLM) reports the one slot each user turn sets, and a justification ledger, a symbolic truth maintenance system, keeps the receipts, a record of why each belief holds, so it can retract and restore the beliefs a change touches. We optimize every prompt, flat and ledger alike, with GEPA under one budget. With the ledger, four open models with thinking disabled or at default effort come within 0.021 JGA of tuned Opus-4.6 on single revisions when given an oracle note naming the dependent slots, and GPT-OSS-120B ties it on restate-then-revert conversations, which test the benchmark's dependency rule. On single revisions, the ledger beats a model's own tuned flat prompt significantly only for Gemma-26B and GPT-OSS-120B. On restate-then-revert, tuned flat prompts alone leave three of the four open models up to 0.32 behind tuned Opus-4.6, and the ledger adds 0.08-0.24 JGA for them. The ledger's extractor writes 4-52x fewer output tokens than a flat prompt per restate-then-revert conversation. Our claims cover value copies that a schema can declare: with links that the LLM infers itself, t…

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.18963v1)
- [PDF](https://arxiv.org/pdf/2612.18963v1)
- [Zep: A Temporal Knowledge Graph Architecture for Agent Memory](https://arxiv.org/abs/2501.13956) (2025, citations: 560)
- [Belief Revision: The Adaptability of Large Language Models Reasoning](https://arxiv.org/abs/2406.19764) (2024, citations: 59)
- [LINC: A Neurosymbolic Approach for Logical Reasoning by Combining Language Models with First-Order Logic Provers](https://arxiv.org/abs/2310.15164) (2023, citations: 380)
- [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) (2023, citations: 2131)
- [DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines](https://arxiv.org/abs/2310.03714) (2023, citations: 1258)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp #keyword/evaluation #keyword/benchmark
