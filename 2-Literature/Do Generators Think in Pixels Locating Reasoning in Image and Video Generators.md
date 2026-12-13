---
title: "Do Generators Think in Pixels? Locating Reasoning in Image and Video Generators"
source: "https://arxiv.org/html/2612.17285v1"
author: "Qianqi Yan, Jinru Han, Kaizhi Zheng, Yuhang Gan, Xin Eric Wang"
published: "2026-12-10"
created: 2026-12-14
description: "Image and video generators are increasingly tested as visual reasoners: given a problem as an image, they must generate the answer. When they succeed, it is unclear whether the reasoning happened in pixels or in words, and when they fail, whether they lacked the answer or the ability to draw it. We separate these cases with PixelProbe, a diagnostic suite curated from existing benchmarks: 1,800 problems from ten benc…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/nlp
  - keyword/multimodal
  - keyword/evaluation
  - keyword/benchmark
  - keyword/reasoning
---

# Do Generators Think in Pixels? Locating Reasoning in Image and Video Generators

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.17285v1)
- published:: 2026-12-10
- updated:: 2026-12-10
- arxiv_id:: 2612.17285v1
- pdf:: https://arxiv.org/pdf/2612.17285v1
- categories:: cs.CV, cs.AI

## Abstract / Summary
Image and video generators are increasingly tested as visual reasoners: given a problem as an image, they must generate the answer. When they succeed, it is unclear whether the reasoning happened in pixels or in words, and when they fail, whether they lacked the answer or the ability to draw it. We separate these cases with PixelProbe, a diagnostic suite curated from existing benchmarks: 1,800 problems from ten benchmarks, from text-only math to visual math to mazes, ARC and Queens, posed in paired views: solve and draw the answer, draw an answer we give, and answer in the model's own words. We test generators grouped by where reasoning can happen: in the denoiser, in a vision-language encoder, or in written text. Only one model solves text and visual math, and it does so by reasoning in text and rewriting the task into an instruction that states the answer; all others, including a unified model with its thinking mode on, solve almost nothing. Yet the same models draw a given answer most of the time, and one model's thinking trace states the correct answer for 28% of numeric problems while its image shows none of them; the successful model draws the value its rewritten instruction states in 98% of filled answer boxes. Apparent solving in pixels is mostly a shortcut: models solve the mazes whose path follows the outer corridor and few others, and given the full solution they still cannot draw ARC grids or Queens boards. Today's generators reason in words, not pixels, and fail most at carrying the answer from words to the image.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.17285v1)
- [PDF](https://arxiv.org/pdf/2612.17285v1)
- [SolveEdit: Benchmarking Visual Problem Solving in Generative Models](https://arxiv.org/abs/2609.35504) (2026, citations: 1)
- [From Evaluation to Enhancement: Benchmarking and Improving Think-with-Video Reasoning for Video Generative Models](https://arxiv.org/abs/2609.11242) (2026, citations: 4)
- [Thinking in Pictures: A Systematic Benchmark for Reasoning-driven Image Generation](https://arxiv.org/abs/2609.02864) (2026, citations: 5)
- [VBVR-Pro: A Scalable and Verifiable Suite for Native Visual Reasoning](https://arxiv.org/abs/2608.26105) (2026, citations: 15)
- [VGI-Bench: Probing Visual Intelligence in Video Generation Models](https://arxiv.org/abs/2608.19583) (2026, citations: 6)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/nlp #keyword/multimodal #keyword/evaluation #keyword/benchmark #keyword/reasoning
