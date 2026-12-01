---
title: "NoLBERT Calls It: What Managers Will Say, and When the Market Knows It"
source: "https://arxiv.org/html/2611.41813v1"
author: "Kevin Foley, Jonathan Hartadi, Shivesh Prakash, Hino Wirachapong Suwanphibun, Swapnil Vatsal"
published: "2026-11-30"
created: 2026-12-02
description: "Kalshi sells contracts that pay a dollar if a company's executives say a given word on their next earnings call. We show that a language model with no view of the future can forecast these words, and that a week before the call it knows something the market does not. NoLBERT-Mentions reads a firm's two previous calls through NoLBERT-Calls, an encoder pretrained on text from 1976 to 1995 and adapted to calls up to 20…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/language-model
  - keyword/nlp
---

# NoLBERT Calls It: What Managers Will Say, and When the Market Knows It

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2611.41813v1)
- published:: 2026-11-30
- updated:: 2026-11-30
- arxiv_id:: 2611.41813v1
- pdf:: https://arxiv.org/pdf/2611.41813v1
- categories:: q-fin.GN, cs.CL, q-fin.ST, q-fin.TR

## Abstract / Summary
Kalshi sells contracts that pay a dollar if a company's executives say a given word on their next earnings call. We show that a language model with no view of the future can forecast these words, and that a week before the call it knows something the market does not. NoLBERT-Mentions reads a firm's two previous calls through NoLBERT-Calls, an encoder pretrained on text from 1976 to 1995 and adapted to calls up to 2023, and adds the word's mention history. On 70,231 contracts from 2025-26 calls it improves on a history-only model by 2.7% in Brier score, level with encoders pretrained on modern financial and web text. Added to the Kalshi price a week before the call, it cuts the price's Brier score by 2.3%; the price then moves a third of the way toward the model, as far as the outcomes justify, and has caught up by the hour of the call. Trading on the disagreement earns +5.4 cents per contract after fees on later calls (t = 3.7), against +0.3 cents for the same rule on the price alone. Backtests on the years an encoder has read flatter FinBERT-Calls 5.5 times as much as NoLBERT-Calls.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2611.41813v1)
- [PDF](https://arxiv.org/pdf/2611.41813v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/language-model #keyword/nlp
