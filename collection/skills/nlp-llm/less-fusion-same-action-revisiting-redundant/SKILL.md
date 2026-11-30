---
name: less-fusion-same-action-revisiting-redundant
description: "Less Fusion, Same Action: Revisiting Redundant Con..."
tags: [cs.RO, cs.AI, cs.CV]
source: arxiv
arxiv_id: 2611.37247v1
utility: 0.89
published: 2026-11-27
---

# Less Fusion, Same Action: Revisiting Redundant Connectivity in Mixture-of-Transformer based Robot Policy Models

**Authors:** Songyao Jin, Kun Zhou, Xinyue Wang, Lukun He, Jinglin Cao...
**Published:** 2026-11-27
**arXiv:** [2611.37247v1](https://arxiv.org/abs/2611.37247v1)
**Categories:** cs.RO, cs.AI, cs.CV, cs.LG
**Utility Score:** 0.89

## Abstract

Mixture-of-Transformers (MoT) robot policies typically maintain dense expert connectivity across network depth, yet it remains unclear how much of this connectivity is actually necessary for downstream adaptation. We conduct a systematic empirical study of expert connectivity redundancy by sparsifying pretrained MoT policies during fine-tuning across multiple architectures and robot manipulation benchmarks. We find that substantial portions of dense expert connectivity can be removed while largely preserving downstream performance, and that different sparse masks with matched budgets achieve similar results, suggesting that no particular subset of expert connections is uniquely indispensable. Motivated by this flexibility, we introduce a structured pruning pattern that concentrates cross-expert connectivity in the early layers of the network. Using early-half fusion as a representative configuration, this design maintains comparable task success while enabling practical deployment simplifications, including truncation of unused conditioning layers and reduction of historical KV-cache storage in autoregressive policies. Deployment measurements further show reductions in loaded parameters, GPU memory, and per-chunk latency. Together, our results suggest that dense expert connectivity in pretrained MoT robot policies is substantially redundant, and that structured pruning provides a simple path toward more efficient deployment without training a new model from scratch.

## Key Contributions

- Novel research in cs.RO, cs.AI
- Published 2026-11-27

## Activation

less, fusion, same, action, revisiting, redundant, connectivity, mixtureoftransformer, based, robot
