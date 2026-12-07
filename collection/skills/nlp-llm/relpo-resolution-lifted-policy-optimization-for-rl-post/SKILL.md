---
name: relpo-resolution-lifted-policy-optimization-for-rl-post
description: "ReLPO: Resolution-Lifted Policy Optimization for RL Post-Training of Autoregressive--Diffusion Language Models"
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.06768v1
utility: 0.86
published: 2026-12-04
---

# ReLPO: Resolution-Lifted Policy Optimization for RL Post-Training of Autoregressive--Diffusion Language Models

**Authors:** Junde Wu, Jiayuan Zhu, Minhao Hu, Weixiang Shen...
**Published:** 2026-12-04
**arXiv:** [2612.06768v1](https://arxiv.org/abs/2612.06768v1)
**Categories:** cs.AI
**Utility Score:** 0.86

## Abstract

Autoregressive (AR)--diffusion hybrid language models combine revisable latent refinement with irreversible token realization, creating a distinct challenge for reinforcement learning (RL) post-training in assigning outcome credit across both forms of decision making. We observe that hybrid generation naturally induces a \emph{native relaxation hierarchy}. Each partially resolved state defines a completion fiber containing all terminal sequences consistent with its committed tokens, while its unresolved latent state determines a continuation distribution over this fiber. Latent refinement reshapes this distribution while preserving possible completions, whereas autoregressive realization progressively contracts the fiber toward a single discrete output. Building on this structure, we introduce \textsc{ReLPO} (\textbf{Resolution-Lifted Policy Optimization}), which propagates terminal outc

## Key Contributions

- ReLPO: resolution-lifted credit assignment for AR-diffusion hybrid LMs - outcome credit split across latent refinement and committed tokens
- Published 2026-12-04

## Activation

relpo, resolution, lifted, policy, optimization, for, rl, post, utility-0.86
