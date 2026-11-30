---
name: sprm-from-cooperative-games-to-marginal-contribution
description: "SPRM: From Cooperative Games to Marginal-Contribut..."
tags: [cs.AI]
source: arxiv
arxiv_id: 2611.37191v1
utility: 0.9
published: 2026-11-27
---

# SPRM: From Cooperative Games to Marginal-Contribution Process Reward Modeling

**Authors:** Yu Bao, Pak Lon Ip, Qiyu Ruan, Xitong Gao, Chengzhong Xu
**Published:** 2026-11-27
**arXiv:** [2611.37191v1](https://arxiv.org/abs/2611.37191v1)
**Categories:** cs.AI
**Utility Score:** 0.9

## Abstract

Process reward models provide step-level feedback for reasoning, but reliable process supervision remains difficult to obtain: human annotations are costly, Monte Carlo rollouts require large sampling budgets, and LLM judges can introduce prompt-sensitive biases. We introduce SPRM, an outcome-only framework that constructs process rewards directly from terminal correctness signals. SPRM views a reasoning trajectory as a temporally ordered cooperative game, where reasoning steps act as participants and the final outcome reward is the shared payoff. Following this allocation view, SPRM learns a differentiable trajectory value function from outcomes and distributes the baseline-relative payoff difference to steps through Aumann-Shapley-style Step Value Integration. We further analyze its Shapley properties under the temporal and causal structure of reasoning trajectories. To stabilize supervision, SPRM incorporates model-counterfactual consistency and estimates a cross-trajectory inherent score that captures each step's context-independent value from semantically similar steps. These signals train a dual-head process reward model that jointly represents trajectory-specific marginal credit and cross-trajectory inherent step value. Across ProcessBench, PRMBench, and Best-of-N reranking on AceMath-RewardBench, SPRM improves first-error localization, marginal-contribution-sensitive evaluation, and test-time reasoning selection over existing open PRMs trained from human, rollout, cur

## Key Contributions

- Novel research in cs.AI
- Published 2026-11-27

## Activation

sprm, cooperative, games, marginalcontribution, process, reward, modeling
