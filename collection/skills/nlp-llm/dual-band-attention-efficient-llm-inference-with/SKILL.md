---
name: dual-band-attention-efficient-llm-inference-with
description: "Dual-Band Attention: Efficient LLM Inference With Lightweight Block Sparsity Est"
tags: [arxiv, nlp-llm]
source: arxiv
arxiv_id: 2612.01823
utility: 0.88
published: 2026-12-02
---

# Dual-Band Attention: Efficient LLM Inference With Lightweight Block Sparsity Estimation

**Authors:** Zheng Liu, Kaixin Huang, Jiaxi Li, Meng Hao, Weizhe Zhang, Hui He
**Published:** 2026-12-02
**arXiv:** [2612.01823](https://arxiv.org/abs/2612.01823)
**Utility Score:** 0.88
**Category:** nlp-llm

## Abstract

As large language models (LLMs) scale to longer context windows, the quadratic complexity of self-attention creates a severe latency bottleneck during the inference prefill phase. Existing sparse attention methods often struggle to balance computational efficiency with inference accuracy. To address this, we propose Dual-Band Attention (DBA), a training-free, dynamic sparse attention mechanism. DBA employs a lightweight estimator utilizing dual-band sampling and tensor folding to efficiently identify high-importance attention blocks. Furthermore, it introduces a Compact Block Mask (CBM) that reduces block mask storage and guides a hardware-aligned block sparse kernel to skip computation and memory accesses for unselected blocks. Evaluations using Llama-3.1-8B-Instruct demonstrate that DBA achieves a 2.07x whole-model prefill speedup over FlashAttention 2 on an NVIDIA A100 GPU and a 1.82x speedup over FlashAttention 3 on an NVIDIA H20 GPU, both at a context length of 128K tokens. Compared with dense attention, DBA scores 0.5 points lower on RULER on average across six input lengths and 0.23 points higher on LongBench.

## Key Points

- Dual-band attention: training-free block-sparse prefill estimation for efficient LLM inference

## Activation

dual, band, attention, efficient, llm, inference, with, 2612.01823
