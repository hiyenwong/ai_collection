---
name: metricbridge-metric-state-readout-from-a
description: "MetricBridge: Metric State Readout from a Frozen E..."
tags: [cs.RO, cs.AI]
source: arxiv
arxiv_id: 2612.03290v1
utility: 1.0
published: 2026-12-02
---

# MetricBridge: Metric State Readout from a Frozen Embodied Model for Multi-Embodiment Manipulation

**Authors:** Xiwen Chen, Zelin Li, Zhiruo Zhou, Yinghao Wang, Xiaojun Zhu...
**Published:** 2026-12-02
**arXiv:** [2612.03290v1](https://arxiv.org/abs/2612.03290v1)
**Categories:** cs.RO, cs.AI
**Utility Score:** 1.0

## Abstract

Robot manipulation depends on metric state: object and end-effector positions and orientations in physical units. Vision-language-action models encode this information in latent features, making state errors difficult to measure or link to failures. We present MetricBridge, the first metric state interface between a frozen embodied vision-language model and a shared multi-embodiment policy. A lightweight readout head estimates state from the frozen model's features. A dynamics prediction module, learned autonomously from positions, provides controller states unavailable from images. A shared policy converts these states into short action sequences (action chunks) for three robot types. With only 17M trainable parameters (0.4% of the frozen 4B backbone), checkpoints trained with the same setup cover four benchmark suites under official protocols. Replacing state estimates with ground truth one component at a time links the WidowX performance loss to the grasped object's pose. MetricBridge achieves state-of-the-art success on WidowX (77.8%) and Google Robot Variant Aggregation (75.9%) among simulator-trained methods that use no reinforcement learning or test-time search, matching or exceeding several recent systems fine-tuned on real-robot data. Without training on perturbed data, it reaches 55.2% on the LIBERO-Plus robot-initial-state tests, well above the highest official leaderboard score. On a real robot arm, initializing from simulation-trained weights raises success from 

## Key Contributions

- Novel research in cs.RO, cs.AI
- Published 2026-12-02

## Activation

metricbridge, metric, state, readout, frozen, embodied, model, multiembodiment, manipulation
