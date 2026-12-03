---
name: diffusionpond-scalable-and-online-reinforcement-learning
description: "DiffusionPOND: Scalable and Online Reinforcement L..."
tags: [cs.LG, cs.AI, cs.CV]
source: arxiv
arxiv_id: 2612.03900v1
utility: 0.92
published: 2026-12-02
---

# DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models

**Authors:** Zhenglin Cheng, Peng Sun, Jun Xie, Jiacheng Liu, Jiaming Liu...
**Published:** 2026-12-02
**arXiv:** [2612.03900v1](https://arxiv.org/abs/2612.03900v1)
**Categories:** cs.LG, cs.AI, cs.CV
**Utility Score:** 0.92

## Abstract

Reinforcement learning (RL) directly on few-step generators reduces rollout cost and avoids the reward degradation incurred when multi-step RL is followed by distillation. However, existing few-step RL methods still rely on pretrained teachers, composite training objectives, reward gradients or learned proxies, or explicit policy likelihoods. To eliminate these dependencies, we introduce DiffusionPOND, an online RL framework for few-step generators based solely on distribution matching over rollouts from the evolving policy. Using black-box rewards, DiffusionPOND ranks rollouts into positive and negative distributions and matches a mixture of the online and negative distributions to the positive target, pulling the generator toward high-reward outputs while pushing it away from low-reward ones. In text-to-image RL at four function evaluations (NFE = 4) on SD3.5-M-Turbo, DiffusionPOND leads few-step baselines on six of seven metrics and ranks among the top two methods on five of seven metrics against 40-step RL baselines. In text-to-video RL at NFE = 4 on Wan2.1, DiffusionPOND outperforms both multi-step and few-step baselines at 1.3B with a VBench score of 84.25, and scales to 14B to improve Gemini-judged test-set video quality by 20.1% over the four-step initialization and 10.9% over the 50-step base model. Scaling further to 33B MiniMax-H3 for joint audio-video RL at NFE = 6, DiffusionPOND effectively reinforces the Pika initialization and achieves competitive performance a

## Key Contributions

- Novel research in cs.LG, cs.AI
- Published 2026-12-02

## Activation

diffusionpond, scalable, online, reinforcement, learning, fewstep, diffusion, models
