---
name: online-world-model-boosted-planning-for-multi-agent
description: "Online World-Model-Boosted Planning for Multi-Agent Quadruped Soccer"
tags: [arxiv, multi-agent-rl]
source: arxiv
arxiv_id: 2611.39423
utility: 0.87
published: 2026-12-02
---

# Online World-Model-Boosted Planning for Multi-Agent Quadruped Soccer

**Authors:** Hanzhong Zhong, Dongjie Zhu, Yu Chen, Xiang Li
**Published:** 2026-12-02
**arXiv:** [2611.39423](https://arxiv.org/abs/2611.39423)
**Utility Score:** 0.87
**Category:** multi-agent-rl

## Abstract

Learning coordinated behaviors in multi-agent systems remains challenging due to delayed scoring events, strong inter-agent coupling, and large joint action spaces, which make model-free exploration highly sample-inefficient. We study this problem in multi-quadruped robot soccer, which is a representative and commonly-used benchmark. Specifically, each robot selects among pretrained repositioning, dribbling, and kicking skills together with continuous command parameters while competing against mobile opponents through self-play. We propose an online model-based multi-agent reinforcement learning framework in which model predictive control (MPC) method serves as a continually improving training-time teacher for decentralized high-level policies. A skill-level world model is learned online from self-play transitions and used by an MPC to optimize hybrid skill selection and continuous skill parameters. To compensate for the limited planning horizon, a learned centralized value function provides long-term guidance during action evaluation. The resulting MPC decisions are subsequently distilled into decentralized high-level policies for efficient execution.

## Key Points

- Online world-model-boosted planning for multi-agent quadruped soccer skills

## Activation

online, world, model, boosted, planning, for, multi, agent, 2611.39423
