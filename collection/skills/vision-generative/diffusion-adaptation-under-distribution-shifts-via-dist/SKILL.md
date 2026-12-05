---
name: diffusion-adaptation-under-distribution-shifts-via-dist
description: "Diffusion Adaptation Under Distribution Shifts via Distributionally Robust Optimization"
tags: [cs.LG, cs.AI]
source: arxiv
arxiv_id: 2612.06059
utility: 0.85
published: 2026-12-03
---

# Diffusion Adaptation Under Distribution Shifts via Distributionally Robust Optimization

**Authors:** 
**Published:** 2026-12-03
**arXiv:** [2612.06059](https://arxiv.org/abs/2612.06059)
**Categories:** cs.LG, cs.AI
**Utility Score:** 0.85

## Abstract

Fine-tuning pretrained diffusion models to optimize downstream utilities is central to their real-world deployment. Existing fine-tuning methods typically optimize average performance under the training distribution but can be vulnerable to test-time distribution shifts. We study shifts in group proportions, such as changes in the relative frequencies of text-prompt categories or protein-backbone classes. To address these shifts, we propose Group Distributionally Robust Generative Optimization (GDRGO), which maximizes worst-case expected reward over a prescribed uncertainty set of group mixtures. Unlike prior approaches that alternate between group-weight estimation and model update, we derive an exact reformulation that decomposes GDRGO into a lightweight group-weight optimization followed by a single fine-tuning run with a specific reward. This decomposition allows to bypass repeated model evaluation to update adversarial group weights during fine-tuning, substantially improving computational efficiency. Experiments on 2D illustrative settings, text-to-image generation with continuous diffusion models, and protein inverse folding with discrete diffusion models demonstrate the practical effectiveness of GDRGO.

## Key Contributions

- GDRGO: single-level DRO fine-tuning of diffusion models against group-proportion shifts; no alternating weight-estimation loop
- Published 2026-12-03

## Activation

diffusion, adaptation, under, distribution, shifts, via, dist, utility-0.85
