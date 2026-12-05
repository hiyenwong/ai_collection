---
name: scaling-laws-for-end-to-end-levjepa-pretraining-compute
description: "Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning"
tags: [cs.LG, cs.AI, cs.CV, stat.ML]
source: arxiv
arxiv_id: 2612.06223
utility: 0.87
published: 2026-12-03
---

# Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning

**Authors:** 
**Published:** 2026-12-03
**arXiv:** [2612.06223](https://arxiv.org/abs/2612.06223)
**Categories:** cs.LG, cs.AI, cs.CV, stat.ML
**Utility Score:** 0.87

## Abstract

The Joint-Embedding Predictive Architecture (JEPA) is a new paradigm of machine learning that learns and predicts in representation space rather than input space, and has thus received wide interest due to its promise in vision and robotics. However, until now, there has been no systematic study of how JEPA pretraining scales. In this work, we study a video JEPA model, LeVJEPA, and derive its scaling laws for encoders of 5.5M--1.01B parameters pretrained on approximately 170,000 hours of video data. We establish an empirical scaling law for training to convergence, a protocol that reflects the current practice of training for more than one pass over data mixtures due to the limited amount of available data. We show that the test loss correlates strongly with downstream performance on tasks across image recognition, video understanding, and robotic manipulation as a function of scale, indicating that the reduction in test loss predicted by our scaling law translates into improved capabilities. We further study the limit of fresh data by fitting a scaling law over one nominal pass, composed mostly of fresh data, and make contact with scaling laws found in the prior literature. Both scaling laws show that LeVJEPA is data efficient, more so on fresh data, and that its compute-optimal allocation assigns a larger share of additional compute to model size than to data. On fresh data, the compute-optimal data size grows nearly as the square root of the model size, suggesting that tra

## Key Contributions

- First systematic JEPA scaling laws: LeVJEPA 5.5M-1.01B on 170k hrs video; convergence-calibrated multi-epoch protocol for representation-learning scaling
- Published 2026-12-03

## Activation

scaling, laws, for, end, to, end, levjepa, pretraining, compute, utility-0.87
