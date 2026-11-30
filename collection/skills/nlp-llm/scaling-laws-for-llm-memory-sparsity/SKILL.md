---
name: scaling-laws-for-llm-memory-sparsity
description: "Scaling Laws for LLM Memory Sparsity..."
tags: [cs.LG, cs.CL]
source: arxiv
arxiv_id: 2611.37471v1
utility: 0.85
published: 2026-11-27
---

# Scaling Laws for LLM Memory Sparsity

**Authors:** Maciej Stefaniak, Romain Lepert, Mart Van Baalen, Rob Hesselink, Paul N. Whatmough...
**Published:** 2026-11-27
**arXiv:** [2611.37471v1](https://arxiv.org/abs/2611.37471v1)
**Categories:** cs.LG, cs.CL
**Utility Score:** 0.85

## Abstract

Sparse memory architectures offer a route to expanding language-model capacity while accessing only a small fraction of parameters per token. Their finer access granularity promises greater sparsity than conventional mixture-of-experts (MoE), but how memory capacity should scale with active computation and training data remains insufficiently understood. We study how architecture and sparsity should vary with parameter and training-compute budgets. We introduce scaling laws for Product Key Memory (PKM) that capture how active parameters, memory capacity, and training tokens jointly determine loss, using 421 measured training endpoints from 44 configurations spanning dense Transformers, PKM, token-indexed memory (STEM), and MoE, with total parameter capacities reaching 21.9B and training budgets reaching 128B tokens. The fitted laws reveal distinct regions of architectural advantage: PKM achieves the lowest predicted loss when capacity is abundant relative to compute, MoE is preferred in an intermediate regime, and dense Transformers become preferable when compute is abundant relative to capacity. Within PKM, increasing capacity at fixed compute favors greater sparsity, whereas increasing compute at fixed capacity favors more active parameters. Along a hardware-calibrated scaling path, PKM maintains lower predicted loss at higher optimal sparsity than MoE, permitting more training tokens and fewer operational FLOPs per token. A complementary roofline analysis estimates a 7.6x 

## Key Contributions

- Novel research in cs.LG, cs.CL
- Published 2026-11-27

## Activation

scaling, laws, memory, sparsity
