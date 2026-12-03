---
name: not-where-you-think-which-steps
description: "Not Where You Think: Which Steps Matter to Robot P..."
tags: [cs.RO, cs.AI, cs.CV]
source: arxiv
arxiv_id: 2612.03212v1
utility: 0.87
published: 2026-12-02
---

# Not Where You Think: Which Steps Matter to Robot Policies

**Authors:** Haoyun Yang, Ziheng Huang, Ruixi Zhou, Junhao Wu, Xueyang Zhou...
**Published:** 2026-12-02
**arXiv:** [2612.03212v1](https://arxiv.org/abs/2612.03212v1)
**Categories:** cs.RO, cs.AI, cs.CV, cs.LG
**Utility Score:** 0.87

## Abstract

A common assumption in robot learning is that the steps that matter are the contact events, such as grasping an object and releasing it. We test it for closed-loop vision-language-action models and world action models with two measures at each phase of an episode. Breaking measures what an error costs: two branches from the same saved simulator state differ only by a brief horizontal push of the hand. Fixing measures what a correction can recover: a residual policy trained with reinforcement learning may act only inside one short window. The assumption does not hold. A push costs the most during the approach before contact, not at the grasp: 7.4 to 34.1 percentage points of success against 4.4 to 13.6 across eight task suites from four benchmarks, significantly more on six. Corrections are hardest to learn at the grasp. We find the cause of this reversal in the closed loop. After a push the hand recovers at most 3.9% of the offset per control step, and the gripper closes once the hand looks close to the object, without waiting for alignment. An offset made just before the grasp is thus still there when the gripper closes; an earlier one has time to shrink. A model built from these measured parts predicts how often an approach push fails: what an error costs depends on how much of it is left when the gripper closes, not on the contact event itself.

## Key Contributions

- Novel research in cs.RO, cs.AI
- Published 2026-12-02

## Activation

where, think, which, steps, matter, robot, policies
