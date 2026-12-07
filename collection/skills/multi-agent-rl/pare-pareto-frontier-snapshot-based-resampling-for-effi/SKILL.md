---
name: pare-pareto-frontier-snapshot-based-resampling-for-effi
description: "PaRe: Pareto Frontier Snapshot-Based Resampling for Efficient Agent RL"
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.07066v1
utility: 0.87
published: 2026-12-04
---

# PaRe: Pareto Frontier Snapshot-Based Resampling for Efficient Agent RL

**Authors:** Xi Chen, Shuai Yang, Renxi Liu, Chen Tang...
**Published:** 2026-12-04
**arXiv:** [2612.07066v1](https://arxiv.org/abs/2612.07066v1)
**Categories:** cs.AI
**Utility Score:** 0.87

## Abstract

Agent reinforcement learning (RL) for long horizon, multi-turn tool-using agents incurs substantial inference and tool-execution costs. However, not all intermediate steps are equally consequential to the quality of the final trajectory. Uniformly allocating rollout computation across entire trajectories can therefore spend substantial resources on steps that provide limited opportunities for improving agent capabilities. We present PaRe, a criterion entropy-weighted snapshot resampling method that identifies frontier states near the model's capability boundary and directs further reasoning and training toward them. PaRe identifies promising resampling points using entropy weighted criterion residuals and resumes exploration from the selected workspace snapshots. Experiments on ClawGym with the Qwen3-4B agent demonstrate that PaRe achieves higher Average@3 and Best-of-3 scores than GRPO 

## Key Contributions

- PaRe: entropy-weighted snapshot resampling concentrates agent-RL rollout compute at frontier states near the capability boundary instead of uniform allocation
- Published 2026-12-04

## Activation

pare, pareto, frontier, snapshot, based, resampling, for, effi, utility-0.87
