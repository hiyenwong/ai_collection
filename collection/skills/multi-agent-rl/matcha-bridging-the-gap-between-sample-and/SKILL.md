---
name: matcha-bridging-the-gap-between-sample-and
description: "MATCHA: Bridging the Gap between Sample and Wall-Clock Efficiency in Model-Based Multi-Agent Reinforcement Learning"
tags: [cs.MA, cs.AI, cs.LG]
source: arxiv
arxiv_id: 2611.40255
utility: 0.85
published: 2026-11-30
---

# MATCHA: Bridging the Gap between Sample and Wall-Clock Efficiency in Model-Based Multi-Agent Reinforcement Learning

**Authors:** 
**Published:** 2026-11-30
**arXiv:** [2611.40255](https://arxiv.org/abs/2611.40255)
**Categories:** cs.MA, cs.AI, cs.LG
**Utility Score:** 0.85

## Abstract

Model-based Multi-Agent Reinforcement Learning (MBMARL) has demonstrated superior sample efficiency compared to model-free baselines. However, its practical impact is often limited by high wall-clock training time. To bridge this gap, we introduce MATCHA, a system-algorithm co-design that makes search-based MBMARL efficient on modern accelerators. At system level, MATCHA implements an end-to-end, device-centric framework that keeps data collection, planning, and learning on the accelerator, massively reducing costly CPU-GPU communication. At the algorithmic level, we propose Path-Guided Frontier Search (PGFS), which selects nodes directly from the frontier of the tree using a global score based on cumulative path statistics. This reduces selection and expansion to a single vectorized tensor operation, avoiding depth-dependent sequential tree traversal on the GPU. Across SMAX, Overcooked, and MPE, MATCHA matches or exceeds the sample efficiency of strong MBMARL baselines while substantially reducing training time, achieving up to $\mathbf{16.3\times}$ end-to-end wall-clock speedup with minimal GPU resources.

## Key Contributions

- MATCHA: device-centric co-design keeps MBMARL data collection/planning/learning on-accelerator; Path-Guided Frontier Search closes sample vs wall-clock gap
- Published 2026-11-30

## Activation

matcha, bridging, the, gap, between, sample, and, utility-0.85
