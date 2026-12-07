---
name: distillation-without-completion-decoupling-on-policy-di
description: "Distillation Without Completion: Decoupling On-Policy Distillation from Full Vocabularies and Full Rollouts"
tags: [cs.LG]
source: arxiv
arxiv_id: 2612.07748v1
utility: 0.86
published: 2026-12-04
---

# Distillation Without Completion: Decoupling On-Policy Distillation from Full Vocabularies and Full Rollouts

**Authors:** Yuyang Zhang, Yuxin Li
**Published:** 2026-12-04
**arXiv:** [2612.07748v1](https://arxiv.org/abs/2612.07748v1)
**Categories:** cs.LG
**Utility Score:** 0.86

## Abstract

On-policy distillation (OPD) trains a student language model on its own rollouts with teacher supervision, mitigating train-inference mismatch. Standard OPD evaluates full-vocabulary KL at every token and, inheriting the episode loop of reinforcement learning, waits for every rollout to finish before updating. Yet neither constraint is inherent to OPD: a small set of sampled candidates suffices for teacher supervision, and causal teacher feedback depends only on the current prefix, allowing updates without waiting for completion. We introduce Distillation Without Completion (DWC), which decouples OPD updates from both full vocabularies and full rollouts to improve token training efficiency without degrading quality. On the vocabulary side, DWC computes restricted forward KL over a student-sampled candidate subset, eliminating dense output projections for both teacher and student. On the 

## Key Contributions

- DWC: on-policy distillation decoupled from full vocabularies (sampled candidates suffice) and full rollouts (causal teacher feedback updates before completion)
- Published 2026-12-04

## Activation

distillation, without, completion, decoupling, on, policy, di, utility-0.86
