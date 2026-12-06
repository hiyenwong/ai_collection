---
name: chalice-hardware-legal-code-and-scale-optimization-for
description: "CHALICE: Hardware-Legal Code and Scale Optimization for FP4 Quantization"
tags: [cs.LG]
source: arxiv
arxiv_id: 2612.04850
utility: 0.85
published: 2026-12-03
---

# CHALICE: Hardware-Legal Code and Scale Optimization for FP4 Quantization

**Authors:** Hongyaoxing Gu, Keke Li, Zhuoyuan Wu, Hengrui Ma...
**Published:** 2026-12-03
**arXiv:** [2612.04850](https://arxiv.org/abs/2612.04850)
**Categories:** cs.LG
**Utility Score:** 0.85

## Abstract

Post-training quantization (PTQ) compresses large language model weights to 4 bits, sharing one low-precision scale across a small block in MXFP4 and NVFP4: E8M0 for MXFP4, E4M3 plus an FP32 multiplier for NVFP4. That scale cannot be optimized continuously and rounded afterwards, because a new scale moves the boundary that decides the codes and new codes move the best scale. We present \textbf{CHALICE}, which optimizes the deployable configuration---codes, stored scales, and global multiplier---under one frozen quadratic objective on the layer output, for symmetric and asymmetric calibration alike. Existing PTQ algorithms generate candidates; one criterion accepts them. The global multiplier is solved in closed form per candidate, an incremental verifier scores candidates exactly at a cost quadratic in the move support rather than in the layer, and a coupled sweep over codes and scales r

## Key Contributions

- CHALICE: jointly optimizes codes, stored scales and global multiplier for FP4 MXFP4/NVFP4 quantization under one frozen quadratic objective
- Published 2026-12-03

## Activation

chalice, hardware, legal, code, and, scale, optimization, for, utility-0.85
