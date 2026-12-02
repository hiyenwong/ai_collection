---
name: sequence-level-score-centering-stabilizes-off-policy
description: "Sequence-Level Score Centering Stabilizes Off-Policy LLM Reinforcement Learning"
tags: [arxiv, multi-agent-rl]
source: arxiv
arxiv_id: 2612.02448
utility: 0.88
published: 2026-12-02
---

# Sequence-Level Score Centering Stabilizes Off-Policy LLM Reinforcement Learning

**Authors:** Ruixiang Zhang
**Published:** 2026-12-02
**arXiv:** [2612.02448](https://arxiv.org/abs/2612.02448)
**Utility Score:** 0.88
**Category:** multi-agent-rl

## Abstract

Numerical differences between rollout and training engines introduce drift into language model reinforcement learning (RL) policy gradients. Score centering (SC) cancels this drift at the token level, where each step independently subtracts the expected score under the sampler. Sequence-level RL methods instead weight an entire response by one bounded importance ratio, enabling mixture-of-experts (MoE) training without routing replay, yet token-level SC leaves substantial drift because each token also shifts that sequence ratio. We introduce sequence-level score centering (SeqSC), which cancels this drift for sequence-level RL by subtracting each token's expected weighted score. Replacing post-hoc bounds with optional stopping on a mean-one running ratio keeps those expected weights in closed form at every prefix, making centering exact for any policy and sampler. Applied to three sequence-level RL methods (Seq-TIS, GSPO, and TOPR), SeqSC trains Qwen3 models from 4B to 30B with zero collapses under quantized, noisy, and stale samplers. Across fifteen mismatch settings, it improves mean evaluation accuracy over SC by 14.6 points for Seq-TIS, 12.7 points for GSPO, and 6.

## Key Points

- Sequence-level score centering stabilizes off-policy MoE RL training without routing replay

## Activation

sequence, level, score, centering, stabilizes, off, policy, 2612.02448
