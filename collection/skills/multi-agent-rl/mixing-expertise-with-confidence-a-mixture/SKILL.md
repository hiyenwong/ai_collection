---
name: mixing-expertise-with-confidence-a-mixture
description: "Mixing Expertise with Confidence: A Mixture of Exp..."
tags: [cs.LG]
source: arxiv
arxiv_id: 2612.03084v1
utility: 0.86
published: 2026-12-02
---

# Mixing Expertise with Confidence: A Mixture of Experts Framework for Robust Multi-Modal Continual Learning

**Authors:** Md Abdullah Al Forhad, Yuansheng Zhu, Abhinab Acharya, Xumin Liu, Qi Yu...
**Published:** 2026-12-02
**arXiv:** [2612.03084v1](https://arxiv.org/abs/2612.03084v1)
**Categories:** cs.LG
**Utility Score:** 0.86

## Abstract

The Mixture of Experts (MoE) framework is widely used in continual learning to mitigate catastrophic forgetting. MoEs typically combine a small inter-task shared parameter space with largely independent expert parameters. However, as the number of tasks increases, the shared space becomes a bottleneck, reintroducing forgetting, while fully independent experts require explicit task ID predictors (e.g., routers), adding complexity. In this work, we eliminate the inter-task shared parameter space and the need for a task ID predictor by enabling expert communication and allowing knowledge to be shared dynamically, akin to human collaboration. We bridge the inter-expert knowledge sharing by leveraging the open-set learning capabilities of a multimodal foundation model (e.g., CLIP), thereby providing "expert priors" that bolster each expert's task-specific representations. Guided by these priors, experts learn calibrated inter-task posteriors. Additionally, multivariate Gaussians over the learned posteriors promote complementary specialization among experts. We propose new evaluation benchmarks that simulate realistic continual learning scenarios, and our prior-conditioned strategy consistently outperforms existing methods across diverse settings without relying on reference datasets or replay memory.

## Key Contributions

- Novel research in cs.LG
- Published 2026-12-02

## Activation

mixing, expertise, confidence, mixture, experts, framework, robust, multimodal, continual, learning
