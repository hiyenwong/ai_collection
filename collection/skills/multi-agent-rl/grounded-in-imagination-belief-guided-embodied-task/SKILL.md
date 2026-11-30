---
name: grounded-in-imagination-belief-guided-embodied-task
description: "Grounded in Imagination: Belief-Guided Embodied Ta..."
tags: [cs.AI, cs.RO]
source: arxiv
arxiv_id: 2611.37955v1
utility: 0.9
published: 2026-11-27
---

# Grounded in Imagination: Belief-Guided Embodied Task Planning in Uncertain, Dynamic Environments

**Authors:** Anqi Li, Yijia Weng, Yang You, Yining Hong, Leonidas Guibas
**Published:** 2026-11-27
**arXiv:** [2611.37955v1](https://arxiv.org/abs/2611.37955v1)
**Categories:** cs.AI, cs.RO
**Utility Score:** 0.9

## Abstract

A robot in a household faces heterogeneous uncertainty: unknown object locations, unstated arrangement preferences, and a housemate who might move things by unclear habits. Such settings require planning that is grounded in imagination: driven not only by the observed state, but also by beliefs about task-relevant unknowns. This leads to two challenges: identifying and representing the task-relevant unknowns among the unbounded possibilities of an open world and revising them from new observations. To address these challenges, we propose BeliefAct, an LLM-based planning framework that identifies and represents task-relevant beliefs as free-form questions with probability-weighted answers, a representation that generalizes beyond a fixed set. To facilitate belief updates, it pairs each hypothesis with a test action that would settle it and the outcome expected if it holds, and updates hypothesis weights by comparing these predictions against subsequent observations. To systematically test planning under heterogeneous uncertainty, we introduce DUET-Bench, a benchmark built on BEHAVIOR-1K with eight household task families, where the initial configuration, the goal interpretation, or an external process is uncertain. On DUET-Bench, BeliefAct achieves the highest overall success rate of 86.7%, the fewest rounds at 61.4 versus 65.3-71.7 for baselines, and the lowest interaction cost of 169.7 m. Under a tighter 60-round budget, it completes 75.0% of episodes versus 65.0-67.5% for a

## Key Contributions

- Novel research in cs.AI, cs.RO
- Published 2026-11-27

## Activation

grounded, imagination, beliefguided, embodied, task, planning, uncertain, dynamic, environments
