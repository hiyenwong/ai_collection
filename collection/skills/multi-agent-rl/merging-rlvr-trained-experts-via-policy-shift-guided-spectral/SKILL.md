---
name: merging-rlvr-trained-experts-via-policy-shift-guided-spectral
description: "Merging RLVR-Trained Experts via Policy-Shift-Guid..."
tags: [cs.LG, stat.ML]
source: arxiv
arxiv_id: 2612.03299v1
utility: 0.93
published: 2026-12-02
---

# Merging RLVR-Trained Experts via Policy-Shift-Guided Spectral Alignment

**Authors:** Geeho Kim, Minsik Choi, Kyle Min, Young Geun Kim, Bohyung Han
**Published:** 2026-12-02
**arXiv:** [2612.03299v1](https://arxiv.org/abs/2612.03299v1)
**Categories:** cs.LG, stat.ML
**Utility Score:** 0.93

## Abstract

We propose Policy-Shift-Guided Spectral Alignment (PSA), a novel model-merging framework for experts independently post-trained using reinforcement learning with verifiable rewards (RLVR). It consolidates these experts into a single model without joint retraining. We first show that existing merging methods fail to preserve RLVR-acquired behaviors by attenuating expert-base log-probability shifts at token positions where an expert diverges from the base model. To address this limitation, PSA formulates a low-rank projection objective that preserves layer outputs along rollout trajectories, identifying expert subspaces active at reasoning-pivotal tokens. Specifically, it constructs a policy-shift-weighted Gram matrix using token-level log-probability differences and uses this matrix to guide the low-rank truncation of each expert update. PSA also polar-orthogonalizes the truncated bases across experts to reduce cross-expert conflict and rescales each retained update to the Frobenius norm of its original task vector before aggregation. Across five Qwen2.5-7B and three Qwen3-1.7B RLVR experts, PSA outperforms existing merging techniques in macro-averaged performance across benchmarks, while retaining expert-induced token-level policy shifts.

## Key Contributions

- Novel research in cs.LG, stat.ML
- Published 2026-12-02

## Activation

merging, rlvrtrained, experts, policyshiftguided, spectral, alignment
