---
name: millie-2-streaming-a-177-billion-parameter-language
description: "Millie 2: Streaming a 177-Billion-Parameter Langua..."
tags: [cs.CL, cs.LG]
source: arxiv
arxiv_id: 2611.41874v1
utility: 0.89
published: 2026-11-30
---

# Millie 2: Streaming a 177-Billion-Parameter Language Model on Phones at Million-Token Context

**Authors:** Ben Krause
**Published:** 2026-11-30
**arXiv:** [2611.41874v1](https://arxiv.org/abs/2611.41874v1)
**Categories:** cs.CL, cs.LG
**Utility Score:** 0.89

## Abstract

Millie 2 runs a 177-billion-parameter language model with a million-token context on a phone with 12 GB of RAM. At that length, its compressed weights and attention data occupy 69.5 GB. On an iPhone 18 Pro, it generates 14.1 tokens/s at short context and 9.9 tokens/s when answering a question about a million-token document. Millie 2 streams model weights by predicting which experts a layer will use and favoring experts whose weights are already in RAM. We propose Residency-Biased Attention (RBA) for streaming attention data. Millie 2 uses an earlier layer's state to score a compact index of the full history, giving a bonus to blocks whose keys and values are already in RAM. The model fetches missing blocks while earlier layers compute. The destination layer then computes attention with the per-token keys and values of its selected blocks. To recover model quality, we keep the compressed weights fixed and train their shared scales under the same expert-selection constraints used on the phone. The resulting model scores close to its parent across reasoning, coding, instruction-following, and agentic benchmarks. We also evaluate browser and Android agents with model inference on the phones. These methods make it practical to run a large language model at long context on a phone even when its compressed weights and attention history together far exceed the phone's RAM.

## Key Contributions

- Novel research in cs.CL, cs.LG
- Published 2026-11-30

## Activation

millie, streaming, billionparameter, language, model, phones, milliontoken, context
