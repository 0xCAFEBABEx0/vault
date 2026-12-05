---
title: "Style or Signature? Emoji Fingerprints of AI Coding Agents in Pull Requests"
source: "https://arxiv.org/html/2612.06172v1"
author: "Zainb Maged Arafa Zahran, Fatma Yousuf Mohamed Abu Al Wafa, Wafaa Mohamed Elsayed Ahmed, Mostafa Mohamed Mostafa Mohamed Elsayed, Timofey Sanko, Yuan Tian"
published: "2026-12-03"
created: 2026-12-06
description: "AI coding agents now open millions of pull requests (PRs) on GitHub, and their descriptions often contain emoji. If each agent uses emoji in its own way, emoji could act as a fingerprint that reveals which agent wrote a PR. However, many of these emoji come from templates: footers, title prefixes and other text that the tool or its configuration adds to many PRs, rather than text the agent writes for that PR. A fing…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/arxiv
  - keyword/nlp
  - keyword/agents
  - keyword/machine-learning
---

# Style or Signature? Emoji Fingerprints of AI Coding Agents in Pull Requests

## Source Metadata
- type:: paper
- source:: [arXiv](https://arxiv.org/html/2612.06172v1)
- published:: 2026-12-03
- updated:: 2026-12-03
- arxiv_id:: 2612.06172v1
- pdf:: https://arxiv.org/pdf/2612.06172v1
- categories:: cs.AI, cs.CL, cs.SE

## Abstract / Summary
AI coding agents now open millions of pull requests (PRs) on GitHub, and their descriptions often contain emoji. If each agent uses emoji in its own way, emoji could act as a fingerprint that reveals which agent wrote a PR. However, many of these emoji come from templates: footers, title prefixes and other text that the tool or its configuration adds to many PRs, rather than text the agent writes for that PR. A fingerprint built on templates would reflect the tool's signature, not the agent's style. We examine this distinction on AIDev, a corpus of 7.69M PRs from six AI coding agents, using a strict detector of Unicode emoji and GitHub shortcodes (ASCII emoticons excluded) and a frequency-based filter that separates template text from composed text. Of all PRs, 41% contain an emoji, but only 8.4% still do once templates are removed: about four in five emoji-bearing PRs contain template emoji only. Title templates matter most for Google's Jules, whose titles often open with a fixed emoji persona prefix. The emoji that agents do compose still differ across agents in density, position and range, and on their own identify the agent well above chance in repositories unseen during training (macro-F1 0.62 vs. 0.17 for chance). The emoji fingerprint of AI coding agents is therefore mostly signature, but an agent-specific style remains. Studies that use PR text to describe or identify agents should remove templates first, since templates inflate the differences between agents.

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [arXiv abstract](https://arxiv.org/abs/2612.06172v1)
- [PDF](https://arxiv.org/pdf/2612.06172v1)
- [AIDev: Studying AI Coding Agents on GitHub](https://arxiv.org/abs/2602.09185) (2026, citations: 73)
- [Fingerprinting AI Coding Agents on GitHub](https://arxiv.org/abs/2601.17406) (2026, citations: 9)
- [PRemo: A Dataset of Emotions Found on Pull Request Discussions](https://sol.sbc.org.br/index.php/sbes/article/download/37010/36795) (2025, citations: 5)
- [An empirical study of emoji use in software development communication](https://escholarship.org/content/qt18p2s3c3/qt18p2s3c3.pdf?t=rtb2mo) (2022, citations: 16)
- [GoEmotions: A Dataset of Fine-Grained Emotions](https://arxiv.org/abs/2005.00547) (2020, citations: 1428)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/arxiv #keyword/nlp #keyword/agents #keyword/machine-learning
