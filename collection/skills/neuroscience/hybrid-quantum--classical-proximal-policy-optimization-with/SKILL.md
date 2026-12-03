---
name: hybrid-quantum--classical-proximal-policy-optimization-with
description: "Hybrid Quantum--Classical Proximal Policy Optimiza..."
tags: [quant-ph, cs.LG]
source: arxiv
arxiv_id: 2612.02991v1
utility: 0.87
published: 2026-12-02
---

# Hybrid Quantum--Classical Proximal Policy Optimization with Variational Quantum Circuits

**Authors:** Sheng-Chieh Tseng, Samuel Yen-Chi Chen, Ying-Jer Kao
**Published:** 2026-12-02
**arXiv:** [2612.02991v1](https://arxiv.org/abs/2612.02991v1)
**Categories:** quant-ph, cs.LG
**Utility Score:** 0.87

## Abstract

Variational quantum algorithms (VQAs) provide a promising route for leveraging noisy intermediate-scale quantum (NISQ) devices and quantum simulators in machine learning. In this work, we propose an end-to-end hybrid quantum--classical reinforcement learning (RL) architecture in which a variational quantum circuit (VQC) replaces the conventional deep neural network feature extractor. Using amplitude embedding, we encode a structured partial observation vector (151 features, zero-padded to 256 dimensions) into an 8-qubit quantum state and integrate the resulting quantum representation into the Proximal Policy Optimization (PPO) framework for stable policy updates. Experiments on MiniGrid demonstrate that the proposed hybrid PPO agent trains faster and more stably than hybrid baselines built on Advantage Actor--Critic (A2C) and Double Deep Q-Network (DDQN) under a shared 50{,}000-episode budget. On MiniGrid 5 by 5 Empty, PPO reaches the theoretical optimal-return level at approximately 20{,}000 episodes and surpasses the best performance of A2C and DDQN within fewer than 10{,}000 episodes, whereas A2C remains below the optimal level at 50{,}000 episodes and DDQN fails to reach the optimum and exhibits late-stage performance degradation within the same 50{,}000-episode budget. We further observe favorable trainable-parameter efficiency in noiseless simulation: the VQC-based agent, with 303 total trainable parameters (80 quantum; 223 classical), achieves performance comparable to

## Key Contributions

- Novel research in quant-ph, cs.LG
- Published 2026-12-02

## Activation

hybrid, quantumclassical, proximal, policy, optimization, variational, quantum, circuits
