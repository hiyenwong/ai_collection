---
name: dart-diffusion-and-autoregressive-modeling-for-trace
description: "DART: Diffusion and AutoRegressive Modeling for Trace Reconstruction in DNA Data"
tags: [arxiv, general-ml]
source: arxiv
arxiv_id: 2612.01768
utility: 0.85
published: 2026-12-02
---

# DART: Diffusion and AutoRegressive Modeling for Trace Reconstruction in DNA Data Storage

**Authors:** Puru Sharma, Care Greene Lee, Zhenhao Gu, Quinn Chua, Hugo Maximus Lim, Weng-Fai Wong
**Published:** 2026-12-02
**arXiv:** [2612.01768](https://arxiv.org/abs/2612.01768)
**Utility Score:** 0.85
**Category:** general-ml

## Abstract

Trace reconstruction is a central challenge in DNA data storage, where the original DNA strand is recovered from multiple noisy reads affected by insertions, deletions, and substitutions. Existing methods often rely on restrictive error models, sequential decoding, or locally defined consensus operations, limiting their ability to reconstruct sequences under complex and heterogeneous noise. In this work, we introduce DART, a diffusion and autoregressive framework for DNA trace reconstruction. Our approach represents reconstruction as the reversal of a discrete corruption process conditioned on an unordered set of noisy reads. A diffusion-based component iteratively constructs a global consensus representation, while an autoregressive refinement module models local dependencies and resolves remaining sequence ambiguities. This combination enables the model to jointly exploit evidence across reads while preserving dependencies along the reconstructed strand. We evaluate DART on synthetic sequencing channels and real DNA storage datasets across a range of read coverages and error rates.

## Key Points

- DART: diffusion+autoregressive trace reconstruction for DNA data storage under complex noise

## Activation

dart, diffusion, and, autoregressive, modeling, for, trace, 2612.01768
