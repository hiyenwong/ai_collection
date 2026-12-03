---
name: snapact-efficient-visual-action-memory-for-long-horizon
description: "SnapAct: Efficient Visual-Action Memory for Long-H..."
tags: [cs.CV, cs.AI, cs.LG]
source: arxiv
arxiv_id: 2612.03522v1
utility: 0.87
published: 2026-12-02
---

# SnapAct: Efficient Visual-Action Memory for Long-Horizon Vision-Language-Action Models

**Authors:** Lufang Chiang, Yu-Cheng Lin, Kang-Shuo Li, Chi-Pin Huang, Fu-En Yang...
**Published:** 2026-12-02
**arXiv:** [2612.03522v1](https://arxiv.org/abs/2612.03522v1)
**Categories:** cs.CV, cs.AI, cs.LG, cs.RO
**Utility Score:** 0.87

## Abstract

Long-horizon memory-dependent manipulation requires Vision-Language-Action (VLA) models to remember past observations and executed actions. While existing methods attach a memory module to maintain visual history, adding more frames to their memory state increases computation and storage overhead without necessarily improving performance, and visual history alone does not record what the robot has done. In this paper, we propose SnapAct, an efficient VLA memory framework that achieves a lightweight and informative memory via visual-action tokens. SnapAct takes a snapshot as a visual anchor at each policy call, and trains a self-supervised action module to summarize the actions executed between these anchors into a token through reconstruction. These visual-action tokens enable memory-enhanced policy learning, turning the VLA into a history-aware policy conditioned on what it saw and did before. Extensive experiments on two long-horizon memory benchmarks demonstrate that SnapAct achieves strong performance with up to $12.8\times$ less computation and $49\times$ less storage than state-of-the-art memories. Its memory further helps the policy imitate demonstrated motions in an action-native manner, while each action token can be decoded back into robot actions, keeping every past moment retrievable.

## Key Contributions

- Novel research in cs.CV, cs.AI
- Published 2026-12-02

## Activation

snapact, efficient, visualaction, memory, longhorizon, visionlanguageaction, models
