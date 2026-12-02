---
name: a-pac-theory-of-post-training-feasibility-compounding
description: "A PAC Theory of Post-Training: Feasibility, Compounding, and Internalization"
tags: [arxiv, general-ml]
source: arxiv
arxiv_id: 2612.02327
utility: 0.88
published: 2026-12-02
---

# A PAC Theory of Post-Training: Feasibility, Compounding, and Internalization

**Authors:** Nam H. Le
**Published:** 2026-12-02
**arXiv:** [2612.02327](https://arxiv.org/abs/2612.02327)
**Utility Score:** 0.88
**Category:** general-ml

## Abstract

Large language models are improved after pretraining by reinforcement learning against verifiable rewards and by iterated distillation of their own reasoning traces. Whether this post-training creates capability or only sharpens what the base model already contains is debated almost entirely through empirics. Here we give the missing learning-theoretic account as a PAC theory. We model post-training as a rollout learner, whose only access to the task is the empirical mean reward of groups of n sampled completions, and ask when a target is probably approximately learnable in this access model. Group means carry Hoeffding precision Theta(1/sqrt(n)), and this single fact organizes the phenomenology: a visibility theorem bounding what any rollout learner can distinguish, so that correct modes rarer than 1/n can be erased without ever being sampled; a feasibility frontier at which inference-time computation of budget c multiplies the learnable signal, flipping a target from exponentially infeasible to cheaply learnable exactly when n c p_0 clears a constant, where p_0 is the base policy's per-attempt success probability; a compounding condition for iterated distillation; and a dichotomy

## Key Points

- PAC theory of post-training: when RLVR and self-distillation create capability vs sharpen existing base skills

## Activation

a, pac, theory, of, post, training, feasibility, compounding, 2612.02327
