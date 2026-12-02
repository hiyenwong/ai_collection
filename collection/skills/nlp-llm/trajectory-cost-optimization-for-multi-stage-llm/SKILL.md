---
name: trajectory-cost-optimization-for-multi-stage-llm
description: "Trajectory-Cost Optimization for Multi-Stage LLM Routing with Finite-Sample Depl"
tags: [arxiv, nlp-llm]
source: arxiv
arxiv_id: 2612.02027
utility: 0.9
published: 2026-12-02
---

# Trajectory-Cost Optimization for Multi-Stage LLM Routing with Finite-Sample Deployment Guarantees

**Authors:** Xueyang Li, Naihao Xu, Gelei Xu, Ching-Hao Chiu, Kun Huang, Danny Z. Chen, Yiyu Shi
**Published:** 2026-12-02
**arXiv:** [2612.02027](https://arxiv.org/abs/2612.02027)
**Utility Score:** 0.9
**Category:** nlp-llm

## Abstract

Multi-stage LLM routing reduces serving cost by deciding after each model call whether to commit the current answer, continue to another model, or defer to a human. Existing cost-aware routers lack finite-sample deployment guarantees, whereas risk-control methods certify prespecified policy families and typically treat cost only post hoc. Consequently, they may spend expensive model calls on queries unlikely to benefit from escalation and cannot directly minimize cost under explicit deployment constraints. To address this gap, we introduce Boundary-Adaptive Bellman Routing (BABR), a certified constrained-control framework for minimizing expected trajectory cost over finite acyclic model graphs under joint selective-risk and minimum-automation-coverage constraints. Its central principle is that routing should depend not only on the current-answer risk, but also on whether any legal continuation is worth its trajectory cost.

## Key Points

- Multi-stage LLM routing with trajectory-cost optimization and finite-sample deployment guarantees

## Activation

trajectory, cost, optimization, for, multi, stage, llm, 2612.02027
