---
name: kalman-posterior-sampling-with-diffusion-priors-and
description: "Kalman Posterior Sampling with Diffusion Priors and Simulation-Based Likelihoods"
tags: [stat.ML, cs.AI]
source: arxiv
arxiv_id: 2612.07328v1
utility: 0.88
published: 2026-12-04
---

# Kalman Posterior Sampling with Diffusion Priors and Simulation-Based Likelihoods

**Authors:** Gérôme Andry, Thomas Savary, François Rozet, Gilles Louppe
**Published:** 2026-12-04
**arXiv:** [2612.07328v1](https://arxiv.org/abs/2612.07328v1)
**Categories:** stat.ML, cs.AI
**Utility Score:** 0.88

## Abstract

In science, measurements are often modeled by stochastic numerical simulators whose randomness is non-Gaussian and whose likelihood and gradients are rarely available. Diffusion posterior sampling usually assumes all three, which rules these simulators out. We introduce Kalman Posterior Sampling (KPS), a sampler in which the diffusion prior and a statistical linearization of the likelihood defined by the simulator enter a common Kalman update through their moments, using simulations alone or gradients when the simulator is differentiable. An inner Gibbs loop keeps the iterates consistent with the diffusion process, preventing errors from accumulating across steps. On latent fluid dynamics and scientific inverse problem benchmarks, KPS outperforms state-of-the-art samplers in accuracy with as few as 16 particles, delivers close-to-calibrated uncertainty, and captures multimodal posteriors

## Key Contributions

- Kalman posterior sampling: diffusion priors + simulation-based likelihoods enter one Kalman update via moments, no gradients needed for non-Gaussian simulators
- Published 2026-12-04

## Activation

kalman, posterior, sampling, with, diffusion, priors, and, utility-0.88
