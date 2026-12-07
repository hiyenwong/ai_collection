---
name: minimax-sparse-attention-2-hardware-efficient-long-cont
description: "MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale"
tags: [cs.LG, cs.AI, cs.CL]
source: arxiv
arxiv_id: 2612.07395v1
utility: 0.87
published: 2026-12-04
---

# MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale

**Authors:** Xunhao Lai, Vito Zhang, Yufeng Yang, Weiqi Xu...
**Published:** 2026-12-04
**arXiv:** [2612.07395v1](https://arxiv.org/abs/2612.07395v1)
**Categories:** cs.LG, cs.AI, cs.CL
**Utility Score:** 0.87

## Abstract

Sparse attention bounds the number of tokens each query attends to, yet reducing theoretical FLOPs does not automatically translate into end-to-end speedups. On modern GPUs, realized efficiency is governed by matrix-units arithmetic intensity, special-function hardware throughput, and the orchestration of computation, communication, and memory access. We present MiniMax Sparse Attention 2 (MSA2), which is co-designed with these hardware constraints. The Main Branch introduces a shared-KV MQA with expanded query heads and larger head dimensions, which elevates arithmetic intensity, amortizes softmax exponential costs, and enables fine-grained block selection. The Index Branch scores blocks by a simple maximum over multi-head logits using only low-precision matrix multiplications and max reductions, and compresses its keys with a learned softmax pooling. A 2-layer lookahead further feeds e

## Key Contributions

- MiniMax Sparse Attention 2: hardware-co-designed sparse attention at frontier scale - shared-KV MQA plus special-function-unit orchestration turns FLOP cuts into speedups
- Published 2026-12-04

## Activation

minimax, sparse, attention, 2, hardware, efficient, long, cont, utility-0.87
