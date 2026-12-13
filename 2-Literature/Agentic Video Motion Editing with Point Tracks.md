---
title: "Agentic Video Motion Editing with Point Tracks"
source: "https://arxiv.org/html/2612.17336v1"
author: "Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, Yao-Chih Lee, Jia-Bin Huang, Yu-Lun Liu"
published: "2026-12-10"
created: 2026-12-14
description: "Many video edits change what happens rather than how things look: a pass should reach another player, or a ball should knock down all ten pins. Such motion edits must change the actions and the events they cause while keeping the rest of the video intact. Yet existing instruction-based editors and video generation models struggle with these tasks. We present an agentic framework for text-driven video motion editing.…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/nlp
  - keyword/multimodal
  - keyword/agents
---

# Agentic Video Motion Editing with Point Tracks

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.17336v1)
- published:: 2026-12-10
- updated:: 2026-12-10
- arxiv_id:: 2612.17336v1
- pdf:: https://arxiv.org/pdf/2612.17336v1
- categories:: cs.CV, cs.AI

## Abstract / Summary
Many video edits change what happens rather than how things look: a pass should reach another player, or a ball should knock down all ten pins. Such motion edits must change the actions and the events they cause while keeping the rest of the video intact. Yet existing instruction-based editors and video generation models struggle with these tasks. We present an agentic framework for text-driven video motion editing. First, a coding agent measures the motion of the source video as point tracks with vision tools and writes code that turns these source tracks into target tracks for the prompt. We then use a track-conditioned video-to-video model to generate the edited video. The target tracks specify where each tracked point moves, so the model follows the edit instead of inferring it from text. The unchanged tracks preserve the rest of the scene. Finally, a fresh session of the agent reviews the result and, if the user approves, revises the tracks. Experiments on edits to actions, interactions, and physical events show that our method improves edit accuracy and preservation compared with open video editors and commercial video generation models. Project page: https://agentic-video-motion-editing.github.io/

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.17336v1)
- [PDF](https://arxiv.org/pdf/2612.17336v1)
- [Depth Pro 2: Sharp and Temporally Consistent Metric Monocular Depth](https://arxiv.org/abs/2611.26603) (2026, citations: 7)
- [Manga2Animate: An Agentic Framework for Faithful Manga Animation with Script and Storyboard Planning](https://arxiv.org/abs/2610.26851) (2026, citations: 2)
- [InfiniDream: Open-Ended Photorealistic 3D Worlds Through Procedural Generation](https://arxiv.org/abs/2610.26853) (2026, citations: 1)
- [One Figure, Every Canvas: Editable Flowchart Relayout via Agentic Pipeline](https://arxiv.org/abs/2610.06852) (2026, citations: 2)
- [4DCodeBench: Benchmarking Agents on Inverse Graphics of Dynamic Scenes](https://arxiv.org/abs/2610.03715) (2026, citations: 35)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/nlp #keyword/multimodal #keyword/agents
