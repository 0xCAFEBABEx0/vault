---
title: "Post-quantum SSH on the Hub"
source: "https://huggingface.co/blog/ssh-post-quantum"
author: "Hugging Face Blog"
published: "2026-12-08"
created: 2026-12-09
description: "Search models, datasets, users... Ctrl K Models Datasets Spaces Buckets Docs Enterprise Pricing More Website Tasks HuggingChat Collections Languages Organizations Community Blog Posts Daily Papers Hardware Learn Discord Forum GitHub Solutions Team & Enterprise Hugging Face PRO Enterprise Support Inference Providers Inference Endpoints Storage Buckets Log In Sign Up Back to Articles a]:hidden'> Post-quantum SSH on th…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/huggingface
  - keyword/nlp
  - keyword/retrieval
  - keyword/machine-learning
---

# Post-quantum SSH on the Hub

## Source Metadata
- type:: blog
- source:: [Hugging Face Blog](https://huggingface.co/blog/ssh-post-quantum)
- published:: 2026-12-08

## Abstract / Summary
Search models, datasets, users... Ctrl K Models Datasets Spaces Buckets Docs Enterprise Pricing More Website Tasks HuggingChat Collections Languages Organizations Community Blog Posts Daily Papers Hardware Learn Discord Forum GitHub Solutions Team & Enterprise Hugging Face PRO Enterprise Support Inference Providers Inference Endpoints Storage Buckets Log In Sign Up Back to Articles a]:hidden"> Post-quantum SSH on the Hub Published December 8, 2026 Update on GitHub Upvote 29 +23 Adrien XciD Foll… Who is affected You are affected if you connect to the Hub over SSH, on your machine or in CI: RSA keys of any size keep working: every OpenSSH client since 7.2 (2016) signs them with SHA-2 ( rsa-sha2-256 or rsa-sha2-512 ). Only older clients, or libraries that always sign with SHA-1, are affected. What you need to do On your machine After the rotation, your next git pull or git push over SSH, or your next SSH connection to a Space or a Job, will stop with: WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED! Install the official keys first, then connect with strict checking: # Remove the old entries from ~/.ssh/known_hosts ssh-keygen -R hf.co ssh-keygen -R ssh.hf.space ssh-keygen -R ssh.hf.jo…

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [Hugging Face Blog](https://huggingface.co/blog)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/huggingface #keyword/nlp #keyword/retrieval #keyword/machine-learning
