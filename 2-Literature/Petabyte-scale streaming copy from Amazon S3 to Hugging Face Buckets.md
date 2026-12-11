---
title: "Petabyte-scale streaming copy from Amazon S3 to Hugging Face Buckets"
source: "https://huggingface.co/blog/hf-s3ream"
author: "Hugging Face Blog"
published: "2026-12-11"
created: 2026-12-12
description: "Search models, datasets, users... Ctrl K Models Datasets Spaces Buckets Docs Enterprise Pricing More Website Team & Enterprise Hugging Face PRO Enterprise Support Inference Providers Inference Endpoints Storage Buckets Log In Sign Up Back to Articles a]:hidden'> Petabyte-scale streaming copy from Amazon S3 to Hugging Face Buckets Published December 11, 2026 Update on GitHub Upvote 14 +8 Mathieu Morlon glutamatt Foll…"
tags:
  - type/literature
  - theme/research
  - theme/learning
  - source/huggingface
  - keyword/retrieval
  - keyword/machine-learning
---

# Petabyte-scale streaming copy from Amazon S3 to Hugging Face Buckets

## Source Metadata
- type:: blog
- source:: [Hugging Face Blog](https://huggingface.co/blog/hf-s3ream)
- published:: 2026-12-11

## Abstract / Summary
Search models, datasets, users... Ctrl K Models Datasets Spaces Buckets Docs Enterprise Pricing More Website Team & Enterprise Hugging Face PRO Enterprise Support Inference Providers Inference Endpoints Storage Buckets Log In Sign Up Back to Articles a]:hidden"> Petabyte-scale streaming copy from Amazon S3 to Hugging Face Buckets Published December 11, 2026 Update on GitHub Upvote 14 +8 Mathieu Morlon glutamatt Follow huggingface :last-child]:mb-0"> When to use hf-s3ream Two ways to start the same copy The hf-s3ream CLI The hf-s3ream Space One petabyte from S3 What to expect for your bucket How it wor… hf-s3ream is built for large datasets: many terabytes, and hundreds of thousands of files. It is open source, and it is the tool we suggest to partners who bring large datasets from S3. To use it from a terminal, install it as an extension of the hf CLI, and start a copy: # if you don't have the hf CLI yet (version 2.4 or later): curl -LsSf https://hf.co/cli/install.sh | bash # add the hf-s3ream extension hf extensions install glutamatt/hf-s3ream # start the copy hf s3ream s3://my-bucket/my/prefix/ hf://buckets/my-org/my-bucket You can also start it from your browser: the hf-s3ream…

## Why it matters for GenAI tracking
- Captured automatically as part of the nightly generative-AI research and technical-blog watchlist.
- Review manually before promoting any idea to `3_Permanent` notes.

## Related Materials
- [Hugging Face Blog](https://huggingface.co/blog)

## Follow-up Questions
- question:: Should this be converted into a permanent insight note?
- question:: Are there implementation details, benchmarks, or released code worth tracking separately?

---
Tags: #type/literature #theme/research #theme/learning #source/huggingface #keyword/retrieval #keyword/machine-learning
