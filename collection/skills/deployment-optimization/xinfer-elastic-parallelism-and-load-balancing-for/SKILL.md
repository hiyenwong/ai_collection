---
name: xinfer-elastic-parallelism-and-load-balancing-for
description: "xInfer: Elastic Parallelism and Load Balancing for Long-Tail Offline LLM Inference"
tags: [cs.DC, cs.AI, cs.PF]
source: arxiv
arxiv_id: 2612.05145
utility: 0.85
published: 2026-12-03
---

# xInfer: Elastic Parallelism and Load Balancing for Long-Tail Offline LLM Inference

**Authors:** Ao Sun, Yinghao Chen, Shiju Wang, Weilin Zhao...
**Published:** 2026-12-03
**arXiv:** [2612.05145](https://arxiv.org/abs/2612.05145)
**Categories:** cs.DC, cs.AI, cs.PF
**Utility Score:** 0.85

## Abstract

Offline LLM inference issues a fixed batch of requests at once and optimizes whole-batch completion time rather than the latency of any single request. It underpins many LLM applications, e.g., data curation, model evaluation, and reinforcement-learning rollout. Their highly skewed, long-tail output lengths expose two weaknesses in inference engines whose TP/DP layout is fixed at launch: (I) low arithmetic intensity: the growing KV-Cache shrinks the runnable batch, pushing it below the hardware ridge point and leaving decode memory-bound. (II) load imbalance: a few long requests keep running after their peers finish, and since generation lengths are unpredictable, no static schedule can avoid it. We present xInfer, an inference system that adapts both its parallel layout and its request placement at runtime. To raise arithmetic intensity, Flexible Parallelism Switching consolidates data-

## Key Contributions

- xInfer: elastic parallelism + load balancing fixes arithmetic-intensity collapse and long-tail imbalance in offline LLM inference incl. RL rollouts
- Published 2026-12-03

## Activation

xinfer, elastic, parallelism, and, load, balancing, for, utility-0.85
