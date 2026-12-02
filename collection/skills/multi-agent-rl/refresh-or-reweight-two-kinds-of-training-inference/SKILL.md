---
name: refresh-or-reweight-two-kinds-of-training-inference
description: "Refresh or Reweight? Two Kinds of Training-Inference Mismatch in LLM Reinforceme"
tags: [arxiv, multi-agent-rl]
source: arxiv
arxiv_id: 2612.02058
utility: 0.86
published: 2026-12-02
---

# Refresh or Reweight? Two Kinds of Training-Inference Mismatch in LLM Reinforcement Learning

**Authors:** Runguo Li (University of Illinois Urbana-Champaign), Dezhen Lu (University of Tübingen), Lingxiang Gao (Swan College, Central South University of Fore
**Published:** 2026-12-02
**arXiv:** [2612.02058](https://arxiv.org/abs/2612.02058)
**Utility Score:** 0.86
**Category:** multi-agent-rl

## Abstract

Reinforcement learning for large language models draws its rollouts from an inference engine that runs older weights at lower precision than the trainer, so every update is off-policy. Existing corrections each repair one failure and expose another: truncated importance sampling slows learning under quantized rollouts, score centering over-sharpens the policy late in training, and trust regions on the lag need a second forward pass. We show that these failures are the uncontrolled terms of a single bias decomposition, and that the mismatch behind them has two kinds that call for different tools: a lag, which a weight refresh removes, and an engine discrepancy, which survives every refresh. We prove that every estimator with bounded importance weights has a bias floor set by the leak, the trainer's probability mass above the weight cap, and that the leak at a refresh and its growth afterwards separate the two kinds online, from the top-K log-probabilities the engine already returns. The resulting method, GRACE, centers every update, refreshes the sampler when the lag part of the leak exceeds a budget, and switches on truncation when the engine discrepancy grows.

## Key Points

- Analyzes refresh-vs-reweight corrections for training-inference mismatch in LLM RL

## Activation

refresh, or, reweight, two, kinds, of, training, inference, 2612.02058
