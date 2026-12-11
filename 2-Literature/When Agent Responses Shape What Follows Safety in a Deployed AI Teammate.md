---
title: "When Agent Responses Shape What Follows: Safety in a Deployed AI Teammate"
source: "https://arxiv.org/html/2612.17122v1"
author: "Sue Hyun Park, Minkyoung Park, Byeongju Kim, Seohyeon Jung, Youngin Cho, Jimin Hong, Hyunseung Kim"
published: "2026-12-10"
created: 2026-12-12
description: "Safety evaluation typically asks whether an AI system responds safely to a harmful user input. For agents that interact with users over many turns, a response can also shape the interaction that follows. We study this problem in a language-model-based, voice-enabled AI teammate deployed in a commercial multiplayer game. Auditing Korean and English interactions from the live service, we find that the main gap in the…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/nlp
  - keyword/evaluation
  - keyword/agents
  - keyword/safety
---

# When Agent Responses Shape What Follows: Safety in a Deployed AI Teammate

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.17122v1)
- published:: 2026-12-10
- updated:: 2026-12-10
- arxiv_id:: 2612.17122v1
- pdf:: https://arxiv.org/pdf/2612.17122v1
- categories:: cs.CL, cs.AI, cs.HC

## Abstract / Summary
Safety evaluation typically asks whether an AI system responds safely to a harmful user input. For agents that interact with users over many turns, a response can also shape the interaction that follows. We study this problem in a language-model-based, voice-enabled AI teammate deployed in a commercial multiplayer game. Auditing Korean and English interactions from the live service, we find that the main gap in the deployed safety specification was not a missing category of harmful content, but how the agent participated in the interaction: it sometimes repeated unsafe speech, accepted problematic relational roles, or made commitments that later resurfaced in ordinary gameplay. We revise the specification accordingly and evaluate whether models can continue safely from reconstructed production histories. When the agent has maintained the safety boundary, increasing user pressure has relatively little effect on harmless-response rates. In contrast, safety degrades sharply as earlier agent failures make up more of the history, even for capable models given the revised specification, and even when those failures are the model's own. A further test suggests that redacting such failures from the history can help. Long-horizon safety thus depends not only on responding safely to the current user, but also on the interaction state an agent's own behavior helps create.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.17122v1)
- [PDF](https://arxiv.org/pdf/2612.17122v1)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/nlp #keyword/evaluation #keyword/agents #keyword/safety
