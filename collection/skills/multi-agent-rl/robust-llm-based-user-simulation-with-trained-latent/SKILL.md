---
name: robust-llm-based-user-simulation-with-trained-latent
description: "Robust LLM-based User Simulation With Trained Latent-State Dynamics"
tags: [arxiv, multi-agent-rl]
source: arxiv
arxiv_id: 2612.02238
utility: 0.85
published: 2026-12-02
---

# Robust LLM-based User Simulation With Trained Latent-State Dynamics

**Authors:** Martin Mladenov, Jihwan Jeong, Hubert Pham, Anushya Subbiah, Craig Boutilier
**Published:** 2026-12-02
**arXiv:** [2612.02238](https://arxiv.org/abs/2612.02238)
**Utility Score:** 0.85
**Category:** multi-agent-rl

## Abstract

User simulators for training and evaluating LLM-based conversational agents must perform well off-policy (i.e., when facing novel agents). Recent work has argued that explicitly modeling user latent state can improve simulator fidelity and off-policy robustness, but treating that state as a latent variable in LLM-based user simulation faces challenges such as intractability and unidentifiability given observational data. Consequently, latent-state simulation has generally been approached heuristically. We develop RUSTLeD, a principled probabilistic framework for latent-state learning that formalizes fine-tuning on latent-state labels as posterior-regularized maximization of the marginal likelihood of observed conversational data, smoothly interpolating between teacher distillation and autoencoding. Our self-normalized importance sampling EM algorithm (SNIS-EM) addresses the problems facing current heuristic approaches. Beyond offering sound probabilistic foundations for latent-state simulation, RUSTLeD yields simulators that generalize better to unseen agents than natural baselines, both in the likelihood of held-out human conversations and in reproducing human behavior.

## Key Points

- Trained latent-state dynamics make LLM user simulators robust off-policy

## Activation

robust, llm, based, user, simulation, with, trained, latent, 2612.02238
