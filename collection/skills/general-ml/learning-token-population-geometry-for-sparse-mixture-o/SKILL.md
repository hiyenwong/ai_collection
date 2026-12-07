---
name: learning-token-population-geometry-for-sparse-mixture-o
description: "Learning Token-Population Geometry for Sparse Mixture-of-Experts"
tags: [cs.LG]
source: arxiv
arxiv_id: 2612.07026v1
utility: 0.87
published: 2026-12-04
---

# Learning Token-Population Geometry for Sparse Mixture-of-Experts

**Authors:** Yiyang Guo, Rui-Jie Zhu, Jing Qiao, Zhongzhu Zhou...
**Published:** 2026-12-04
**arXiv:** [2612.07026v1](https://arxiv.org/abs/2612.07026v1)
**Categories:** cs.LG
**Utility Score:** 0.87

## Abstract

Routing in sparse mixture-of-experts models governs both token-level computation and each expert's training population. Load balancing regulates expert traffic, not how assigned representations are organized in hidden space. Measurements of assigned inputs in DeepSeek-V4-Flash and MiniMax-M2.7 show separated mean directions and local groupings, motivating historical population geometry as a training reference. We introduce the Geometry-Guided Learnable Router (GGLR), which maintains exponential moving average (EMA) population means to center and scale the selector inputs in population-relative coordinates and uses target-direction changes to guide router updates, while selection-only biases separately regulate utilization. We analyze how these coordinates transform pairwise logits and show that under stationary zero-mean, temporally uncorrelated observation noise of constant variance, st

## Key Contributions

- GGLR: MoE routers guided by EMA population geometry of assigned tokens - load balancing ignores how expert populations organize in hidden space
- Published 2026-12-04

## Activation

learning, token, population, geometry, for, sparse, mixture, o, utility-0.87
