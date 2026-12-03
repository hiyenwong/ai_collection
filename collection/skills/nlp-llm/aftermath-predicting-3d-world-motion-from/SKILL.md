---
name: aftermath-predicting-3d-world-motion-from
description: "AfterMath: Predicting 3D World Motion from Human a..."
tags: [cs.CV, cs.AI, cs.RO]
source: arxiv
arxiv_id: 2612.04328v1
utility: 0.99
published: 2026-12-02
---

# AfterMath: Predicting 3D World Motion from Human and Robot Actions

**Authors:** Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj
**Published:** 2026-12-02
**arXiv:** [2612.04328v1](https://arxiv.org/abs/2612.04328v1)
**Categories:** cs.CV, cs.AI, cs.RO
**Utility Score:** 0.99

## Abstract

Anticipating how the world will respond to our actions is a central aspect of physical intelligence. We study this problem through action-conditioned 3D point trajectory prediction: given an initial image, its 3D pointmap, and a sequence of intended human or robot motions, we predict how points in the scene will move. We present AfterMath, which repurposes a pretrained video diffusion backbone to forecast these trajectories in a single forward pass, without iterative denoising. On a single RTX PRO 6000 Blackwell, AfterMath forecasts 21 future frames in one second, with peak GPU memory usage of 8.7 GB. We represent actions through the 3D surface geometry of human hands and robot arms, providing a common geometric input across embodiments. To predict the motion of objects over time, we jointly predict point displacement, velocity, and acceleration, with motion-aware supervision and consistency constraints among these predictions. We evaluate this formulation on human interaction videos and demonstrations from five robot embodiments. On out-of-distribution human evaluations, AfterMath improves dynamics quality (DQS) by 53.3% over state-of-the-art methods. It also reaches comparable dynamics quality with 4.6x fewer training epochs on the human benchmark. Finally, we translate human gestures performed without an object into predicted object trajectories that guide robot execution across five real-world manipulation tasks.

## Key Contributions

- Novel research in cs.CV, cs.AI
- Published 2026-12-02

## Activation

aftermath, predicting, world, motion, human, robot, actions
