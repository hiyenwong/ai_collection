---
name: veilgrpo-observation-masked-grpo-for-robust-multi-turn
description: "VeilGRPO: Observation-Masked GRPO for Robust Multi-Turn LLM Agents"
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.05497
utility: 0.87
published: 2026-12-03
---

# VeilGRPO: Observation-Masked GRPO for Robust Multi-Turn LLM Agents

**Authors:** Jianwei Sun, Jiaxuan Xie, Shichen Yang, Wenhui Luo...
**Published:** 2026-12-03
**arXiv:** [2612.05497](https://arxiv.org/abs/2612.05497)
**Categories:** cs.AI
**Utility Score:** 0.87

## Abstract

Omission, truncation, and compression of historical tool results alter the decision basis of LLM agents in multi-turn interaction tasks, whereas GRPO training under full observation does not optimize for these conditions. We propose VeilGRPO, which samples full-context trajectories and, at the update stage, randomly masks input tool observations and excludes the immediately following response from the loss---without extra environment interaction. A gradient decomposition of the masked-view update explains the complementarity of observation masking and next-response filtering, and ablations confirm that only their combination is best or tied-best under every condition. On WebShop, ALFWorld, ScienceWorld, and DeepSearch multi-hop QA, VeilGRPO outperforms the baseline under full observation in most cases and substantially improves robustness under missing history: retaining only the latest 

## Key Contributions

- VeilGRPO: observation masking at update time + next-response loss filtering makes GRPO multi-turn agents robust to omitted/truncated/compressed tool results; gradient decomposition explains the complementarity
- Published 2026-12-03

## Activation

veilgrpo, observation, masked, grpo, for, robust, multi, turn, utility-0.87
