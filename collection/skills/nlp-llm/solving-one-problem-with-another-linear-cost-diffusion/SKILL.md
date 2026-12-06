---
name: solving-one-problem-with-another-linear-cost-diffusion
description: "Solving One Problem with Another: Linear-Cost Diffusion for Long-Context Language Modeling"
tags: [cs.CL, cs.AI]
source: arxiv
arxiv_id: 2612.05460
utility: 0.85
published: 2026-12-03
---

# Solving One Problem with Another: Linear-Cost Diffusion for Long-Context Language Modeling

**Authors:** Jiaquan Zhang, Yunbo Long, Pengze Li, Zihang Zeng...
**Published:** 2026-12-03
**arXiv:** [2612.05460](https://arxiv.org/abs/2612.05460)
**Categories:** cs.CL, cs.AI
**Utility Score:** 0.85

## Abstract

Long-context generation must integrate distant evidence while controlling the cost of repeated token prediction. We present LaLanD (Linear Attention Language Diffusion), which combines absorbing-mask diffusion with bidirectional RWKV-7 recurrence. Each round predicts unresolved tokens from the observed context and previously revealed answer tokens. Independently parameterized forward and reverse RWKV-7 streams are combined by a token- and feature-dependent gate. Noise-level modulation conditions the fused representation on the denoising stage. This design integrates visible evidence from both directions within each pass, while the evolving answer canvas supplies updated conditioning across rounds. LaLanD 1.3B, trained from scratch on 120B DCLM tokens, achieves lower masked-diffusion perplexity estimates on five of seven test corpora than published full-attention MDLM and DiffuMamba resul

## Key Contributions

- LaLanD: absorbing-mask diffusion fused with bidirectional RWKV-7 recurrence for linear-cost long-context language modeling
- Published 2026-12-03

## Activation

solving, one, problem, with, another, linear, cost, diffusion, utility-0.85
