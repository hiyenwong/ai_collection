---
name: say-what-you-see-interpretable-sparse-autoencoder
description: "Say What You See: Interpretable Sparse Autoencoder Gating for Vision-Language Hallucination Reduction"
tags: [cs.CV, cs.CL, cs.LG]
source: arxiv
arxiv_id: 2612.07587v1
utility: 0.86
published: 2026-12-04
---

# Say What You See: Interpretable Sparse Autoencoder Gating for Vision-Language Hallucination Reduction

**Authors:** Yiting Liu, Zhi-Hong Deng
**Published:** 2026-12-04
**arXiv:** [2612.07587v1](https://arxiv.org/abs/2612.07587v1)
**Categories:** cs.CV, cs.CL, cs.LG
**Utility Score:** 0.86

## Abstract

Vision-language models hallucinate, emitting tokens whose semantics the image does not support. Existing decoding-time corrections rely on brittle contrastive signals and provide no explicit account of what the image contains. Such corrections require labeled data or an additional forward pass, leading to inefficiency, instability, and poor interpretability. We propose SaySee, a label-free single-pass approach that makes image content interpretable by training a sparse autoencoder on a frozen VLM's visual activations in a self-supervised manner. At each step, SaySee measures the coherence between the model's candidate tokens and the concepts the image actually supports before gating the output distribution toward the coherent ones. Across four recent VLMs and two generative benchmarks, SaySee consistently outperforms seven decoding-time baselines, establishing a new Pareto frontier with 

## Key Contributions

- SaySee: label-free SAE gating on frozen VLM visual activations gives interpretable image-content coherence scores that reduce hallucination in one pass
- Published 2026-12-04

## Activation

say, what, you, see, interpretable, sparse, autoencoder, utility-0.86
