---
name: kanroute-learned-adaptive-expert-routing-for-energy-eff
description: "KANRoute: Learned Adaptive Expert Routing for Energy-Efficient Mixture-of-Experts Language Models"
tags: [cs.LG, cs.CL]
source: arxiv
arxiv_id: 2612.06719v1
utility: 0.86
published: 2026-12-04
---

# KANRoute: Learned Adaptive Expert Routing for Energy-Efficient Mixture-of-Experts Language Models

**Authors:** Walaa Amer, Fadi Kurdahi
**Published:** 2026-12-04
**arXiv:** [2612.06719v1](https://arxiv.org/abs/2612.06719v1)
**Categories:** cs.LG, cs.CL
**Utility Score:** 0.86

## Abstract

Mixture-of-Experts language models run a fixed number of experts for every token, although many tokens need fewer. We present KANRoute, a retrofit that adds a small Kolmogorov-Arnold Network layer to the frozen router of a pretrained model. The layer learns a correction to the router scores so that top-p routing stops earlier on easy tokens, while the selected experts keep their original weights and a single threshold sets the quality and computation trade-off at inference time. On Qwen3-30B-A3B, interpolated to a matched five percent perplexity increase, KANRoute runs 6.15 of 8 experts per token, against 7.24 for the best training-free baseline, and it saves the most decoding energy of all methods tested. On an NVIDIA Jetson AGX Orin embedded platform, at about a two percent perplexity increase, it saves 12.0% and 11.3% of the energy per token on Qwen1.5-MoE-A2.7B and OLMoE-1B-7B at bat

## Key Contributions

- KANRoute: frozen-router KAN correction stops top-p expert routing earlier on easy tokens - 6.15/8 experts per token at matched perplexity
- Published 2026-12-04

## Activation

kanroute, learned, adaptive, expert, routing, for, energy, eff, utility-0.86
