---
name: pickpack-scaling-context-extension-to-millions-of
description: "PickPack: Scaling Context Extension To Millions Of Tokens With Sparse Attention"
tags: [arxiv, nlp-llm]
source: arxiv
arxiv_id: 2612.01902
utility: 0.86
published: 2026-12-02
---

# PickPack: Scaling Context Extension To Millions Of Tokens With Sparse Attention

**Authors:** Kumar Krishna Agrawal, Vihaan Thaker, Keshaw Ranjan, Prithvi Dixit, Aditya Desai
**Published:** 2026-12-02
**arXiv:** [2612.01902](https://arxiv.org/abs/2612.01902)
**Utility Score:** 0.86
**Category:** nlp-llm

## Abstract

Due to a growing range of applications, long-context processing and long-form generation with AI are becoming increasingly common, particularly with the transition to agentic workloads. Agents are long-lived, continuously produce and consume streams of tokens, and base their subsequent responses on their entire interaction history; multi-agent systems can further amplify this token volume. Models capable of processing long contexts are therefore increasingly necessary, but training with larger context windows is expensive, so most models are trained with windows of 32K to 256K tokens. Application demands can extend to millions of tokens, which creates a need for training-free context extension. Training-free context extension presents two key challenges: (1) out-of-distribution context embeddings, where unseen context lengths can shift attention distributions away from those seen during training, and (2) computational complexity, since attention's quadratic cost makes processing millions of tokens expensive.

## Key Points

- PickPack: sparse-attention context extension to millions of tokens for agentic workloads

## Activation

pickpack, scaling, context, extension, to, millions, of, 2612.01902
