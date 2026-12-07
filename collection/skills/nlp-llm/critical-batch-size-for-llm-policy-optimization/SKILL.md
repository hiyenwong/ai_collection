---
name: critical-batch-size-for-llm-policy-optimization
description: "Critical Batch Size for LLM Policy Optimization"
tags: [cs.LG]
source: arxiv
arxiv_id: 2612.07110v1
utility: 0.87
published: 2026-12-04
---

# Critical Batch Size for LLM Policy Optimization

**Authors:** Rachit Bansal, Clara Mohri, Natalie Abreu, David Alvarez-Melis...
**Published:** 2026-12-04
**arXiv:** [2612.07110v1](https://arxiv.org/abs/2612.07110v1)
**Categories:** cs.LG
**Utility Score:** 0.87

## Abstract

Policy optimization has become the dominant post-training technique for large language models, but it is computationally expensive. In pretraining, the critical batch size (CBS) characterizes the limit of efficient batch scaling: below this scale, increasing the batch size yields approximately proportional reductions in the training steps needed to reach a target performance. However, CBS remains poorly understood in LLM policy optimization, where batch size depends on both the number of prompts and the number of generations per prompt, and the objective changes with the policy. We provide theoretical and empirical insights into the CBS for LLM policy optimization, specifically for on-policy GRPO. Our theoretical framework decomposes gradient noise into between-prompt and within-prompt components, suggesting that increasing the number of prompts reduces both sources of noise, whereas inc

## Key Contributions

- Critical batch size theory for LLM policy optimization: batch = prompts x generations changes the scaling structure vs pretraining; practical frontier derived
- Published 2026-12-04

## Activation

critical, batch, size, for, llm, policy, optimization, utility-0.87
