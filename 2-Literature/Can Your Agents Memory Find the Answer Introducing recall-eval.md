---
title: "Can Your Agent's Memory Find the Answer? Introducing recall-eval"
source: "https://huggingface.co/blog/recall-eval"
author: "Hugging Face Blog"
published: "2026-12-09"
created: 2026-12-10
description: "Search models, datasets, users... Ctrl K Models Datasets Spaces Buckets Docs Enterprise Pricing More Website Team & Enterprise Hugging Face PRO Enterprise Support Inference Providers Inference Endpoints Storage Buckets Log In Sign Up Back to Articles a]:hidden'> Can Your Agent's Memory Find the Answer? Introducing recall-eval Published December 9, 2026 Update on GitHub Upvote 4 David Corvoysier dacorvo Follow :last-…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/huggingface
  - keyword/nlp
  - keyword/retrieval
  - keyword/evaluation
  - keyword/agents
  - keyword/machine-learning
---

# Can Your Agent's Memory Find the Answer? Introducing recall-eval

## Source Metadata
- type:: blog
- source:: [Hugging Face Blog](https://huggingface.co/blog/recall-eval)
- published:: 2026-12-09

## Abstract / Summary
Search models, datasets, users... Ctrl K Models Datasets Spaces Buckets Docs Enterprise Pricing More Website Team & Enterprise Hugging Face PRO Enterprise Support Inference Providers Inference Endpoints Storage Buckets Log In Sign Up Back to Articles a]:hidden"> Can Your Agent's Memory Find the Answer? Introducing recall-eval Published December 9, 2026 Update on GitHub Upvote 4 David Corvoysier dacorvo Follow :last-child]:mb-0"> Six sets of coding-agent and chat transcripts in three languages Questions that don't give away the answer How to score your memory tool on recall-eval Validating recall-eval… LongMemEval was not a good fit: it is built from chat histories, while a coding agent's sessions are mostly tool calls and tool results. So we built huggingface/recall-eval , a dataset for measuring how well memory tools find answers in real coding-agent transcripts. The dataset includes standard session traces in Parquet, message-level ground truth, a zero-dependency scorer and a baseline memory tool , so anyone can evaluate their own solution. Six sets of coding-agent and chat transcripts in three languages The recall-eval dataset holds 676 questions across six sets in English, Chi…

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [Hugging Face Blog](https://huggingface.co/blog)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/huggingface #keyword/nlp #keyword/retrieval #keyword/evaluation #keyword/agents #keyword/machine-learning
