---
name: weave-compressing-state-changes-along-native
description: "WEAVE: Compressing State Changes Along Native Evol..."
tags: [cs.AI, cs.LG]
source: arxiv
arxiv_id: 2611.36893v1
utility: 0.87
published: 2026-11-27
---

# WEAVE: Compressing State Changes Along Native Evolution in Linear Attention LLMs

**Authors:** Zedong Liu, Xinyang Ma, Man Liu, Bing Lu, Chen Yuhan...
**Published:** 2026-11-27
**arXiv:** [2611.36893v1](https://arxiv.org/abs/2611.36893v1)
**Categories:** cs.AI, cs.LG
**Utility Score:** 0.87

## Abstract

A new generation of hybrid linear-attention models replaces much of the growing KV cache with fixed-size recurrent states. Yet agent serving must retain many of these states as checkpoints for prefix reuse across turns and branches, creating substantial GPU-memory pressure and costly prefix recomputation under load. We present WEAVE, a training-free approach that encodes state changes from a shared anchor and efficiently constructs these compact representations from the model's native updates. WEAVE combines shared-anchor residuals, recurrence-driven encoding from native model updates, and periodic compaction with fused GPU kernels for efficient online serving. We evaluate WEAVE on Qwen3.5-35B-A3B and Kimi-Linear-48B across reasoning, long-context, and agentic workloads. WEAVE compresses recurrent checkpoints by up to 4.26x while maintaining task quality and outperforming INT8 and INT4 quantization on all six benchmarks. Integrated into vLLM's native prefix-cache path, the reduced state footprint lowers prefix eviction and recomputation under memory pressure, yielding up to 6.96x lower TTFT and 3.14x higher token goodput under SLO constraints.

## Key Contributions

- Novel research in cs.AI, cs.LG
- Published 2026-11-27

## Activation

weave, compressing, state, changes, along, native, evolution, linear, attention, llms
