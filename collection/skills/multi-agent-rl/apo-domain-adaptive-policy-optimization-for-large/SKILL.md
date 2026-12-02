---
name: apo-domain-adaptive-policy-optimization-for-large
description: "$δ$-APO: Domain Adaptive Policy Optimization for Large Multimodal Learning"
tags: [arxiv, multi-agent-rl]
source: arxiv
arxiv_id: 2612.02008
utility: 0.88
published: 2026-12-02
---

# $δ$-APO: Domain Adaptive Policy Optimization for Large Multimodal Learning

**Authors:** Thanh-Dat Truong, Huu-Thien Tran, Vinh-Tiep Nguyen, Ashley Dowling, Bhiksha Raj, Khoa Luu
**Published:** 2026-12-02
**arXiv:** [2612.02008](https://arxiv.org/abs/2612.02008)
**Utility Score:** 0.88
**Category:** multi-agent-rl

## Abstract

Large Multimodal Models (LMMs) encounter distribution shifts when deployed in environments without target response annotations. Unsupervised domain adaptation addresses this setting, but adapting variable-length responses requires feedback that guides transfer while preserving multimodal correctness. To address this problem, we propose Domain-Adaptive Policy Optimization DAPO or ($\delta$-APO), which derives sequence-level rewards from labeled source pairs and unlabeled target inputs without a learned reward model. Our $\delta$-APO approach presents two complementary signals: a domain discrepancy reward that guides target behavior toward correct source behavior, and a compatibility reward that discourages input-inconsistent alignment. Both arise as analytical witnesses of explicit Maximum Mean Discrepancy objectives over frozen reference-model representations. Group Relative Policy Optimization uses these rewards to update the LMM without human preferences or a learned value function. We establish that the dual rewards recover the adaptation policy gradient, characterize compatibility separation, and derive a target-risk bound under behavior sufficiency.

## Key Points

- Domain-adaptive policy optimization for LMMs: sequence-level rewards from labeled source data under shift

## Activation

apo, domain, adaptive, policy, optimization, for, large, 2612.02008
