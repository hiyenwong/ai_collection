---
name: what-survives-the-noise-latent-diagnostics
description: "What Survives the Noise? Latent Diagnostics and Ta..."
tags: [cs.CV, cs.LG]
source: arxiv
arxiv_id: 2612.03758v1
utility: 0.92
published: 2026-12-02
---

# What Survives the Noise? Latent Diagnostics and Target-Aware Noising

**Authors:** David Chikovani, Kirill Malakhov, Ilya Vasiliev, Valeria Kobenko, Denis Parkhomenko
**Published:** 2026-12-02
**arXiv:** [2612.03758v1](https://arxiv.org/abs/2612.03758v1)
**Categories:** cs.CV, cs.LG
**Utility Score:** 0.92

## Abstract

Learning a variational autoencoder (VAE) for latent diffusion requires balancing faithful reconstruction with representations that are easy to generate. We analyze how latent spatial structure, spectral power, and semantic robustness relate to generation quality. The strongest tokenizers in our study share characteristic correlation and spectral profiles, and revisiting REPA-E shows that retaining noisy semantic alignment while removing its full generative branch improves downstream quality. These insights motivate TAN-VAE (Target-Aware Noising), which assigns stronger corruption to semantic alignment and milder corruption to detail preservation. The two targets thus impose different robustness requirements on a shared latent representation. Assigning cleaner inputs to the detail branch improves reconstruction while retaining noise robustness; allocation controls show gains in prompt following and FD-CLIP over shared-noise and semantic-only training. At 100K generator training steps under DiffusionBench, TAN-VAE outperforms 11 public VAE baselines on GenEval2 (62.35 AM) and both CLIP and DINOv2 Fréchet distances. It also ranks first or second on all reconstruction metrics across two evaluation datasets.

## Key Contributions

- Novel research in cs.CV, cs.LG
- Published 2026-12-02

## Activation

what, survives, noise, latent, diagnostics, targetaware, noising
