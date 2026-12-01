---
name: tar-tool-attributed-regularization-for-search-efficient-multimodal
description: "TAR: Tool-Attributed Regularization for Search-Eff..."
tags: [cs.CV, cs.AI, cs.CL]
source: arxiv
arxiv_id: 2611.40947v1
utility: 0.86
published: 2026-11-30
---

# TAR: Tool-Attributed Regularization for Search-Efficient Multimodal Agents

**Authors:** Yang Xu, Shaohang Wei, Yongcan Yu, Houfeng Wang, Kai Ming Ting...
**Published:** 2026-11-30
**arXiv:** [2611.40947v1](https://arxiv.org/abs/2611.40947v1)
**Categories:** cs.CV, cs.AI, cs.CL
**Utility Score:** 0.86

## Abstract

External search helps multimodal agents answer questions beyond their parametric knowledge, yet excessive retrieval inflates tool-use costs. Penalizing search costs during training reduces call frequency, but treats equally costly correct trajectories alike, discouraging useful retrieval alongside redundant calls. We introduce Tool-Attributed Regularization (TAR), a training-time method that assigns search penalties according to how strongly the interaction trace supports the final response. Keeping the original multimodal input fixed, TAR uses the agent itself to compare the likelihood of a completed response with and without its intermediate trace, yielding a bounded Tool Credit Score. During reinforcement learning, TAR penalizes only correct searches with weak trace support and adds no extra cost at inference time. Across SimpleVQA, DynVQA, and MMSearch on Qwen3.5-9B and Qwen3.5-35B-A3B, TAR lowers search rate by nearly 20% (from over 95% to 76%-79%) relative to Vanilla GRPO while keeping average accuracy within 0.5%. TAR also outperforms existing cost-penalized baselines by 1.94%-13.60% in average accuracy across both backbones.

## Key Contributions

- Novel research in cs.CV, cs.AI
- Published 2026-11-30

## Activation

toolattributed, regularization, searchefficient, multimodal, agents
