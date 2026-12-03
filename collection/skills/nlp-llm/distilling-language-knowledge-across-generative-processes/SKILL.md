---
name: distilling-language-knowledge-across-generative-processes
description: "Distilling Language Knowledge Across Generative Pr..."
tags: [cs.CL, cs.LG]
source: arxiv
arxiv_id: 2612.03006v1
utility: 0.92
published: 2026-12-02
---

# Distilling Language Knowledge Across Generative Processes

**Authors:** Yangtian Zhang, Yizhe Zhang, Hanqing Zeng, Yuxin Xiao, David van Dijk...
**Published:** 2026-12-02
**arXiv:** [2612.03006v1](https://arxiv.org/abs/2612.03006v1)
**Categories:** cs.CL, cs.LG
**Utility Score:** 0.92

## Abstract

Diffusion language models enable parallel text generation. Prior work has shown that distillation from pretrained autoregressive (AR) models offers a promising route to acquiring strong language capabilities. However, the causal-prefix supervision used in prior work does not fully account for the mismatch between the two generation processes: an AR teacher predicts from a left prefix, while a diffusion student reconstructs missing text using observed context on both sides. To address this mismatch, we introduce CrossDLM, a framework for distilling language knowledge across these generative processes. CrossDLM uses the teacher's sequence-level scores to evaluate candidate tokens in the context of subsequent text, providing supervision for bidirectional reconstruction. This supervision incorporates visible evidence while accounting for uncertainty in unresolved content. Shared teacher computation across token alternatives and aggregation over a small number of student-generated completions make this supervision practical. With on-policy self-distillation, CrossDLM converts pretrained AR checkpoints into DLMs using approximately 0.10B generated rollout tokens per model. It outperforms causal-prefix distillation across a range of benchmarks and model families.

## Key Contributions

- Novel research in cs.CL, cs.LG
- Published 2026-12-02

## Activation

distilling, language, knowledge, across, generative, processes
