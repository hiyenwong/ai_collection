---
name: remove-compensate-fold-or-factorize-benchmarking-ffn
description: "Remove, Compensate, Fold or Factorize? Benchmarking FFN Neuron Pruning in LLMs"
tags: [cs.LG]
source: arxiv
arxiv_id: 2612.05711
utility: 0.86
published: 2026-12-03
---

# Remove, Compensate, Fold or Factorize? Benchmarking FFN Neuron Pruning in LLMs

**Authors:** 
**Published:** 2026-12-03
**arXiv:** [2612.05711](https://arxiv.org/abs/2612.05711)
**Categories:** cs.LG
**Utility Score:** 0.86

## Abstract

Pruning feed-forward neurons yields smaller dense LLMs, but published results confound methods with models, budgets, calibration and recovery. We classify methods by neuron operation and benchmark 28 with public code, plus four controls, on six models, with authors' recipes and shared defaults. At equal feed-forward width, a least-squares refit of most selectors' kept neurons halves their mean zero-shot spread (15.1 to 7.8) and raises magnitude selection from below random to above refitted random, which still trails the best by 2.7-8.3 points on 7-8B models. For the best methods, MMLU degrades faster than zero-shot accuracy. Width pruning reduces batch-1 decode latency only with CUDA graphs.

## Key Contributions

- 28 FFN-pruning methods benchmarked under shared protocols: least-squares refit of kept neurons halves method spread (15.1->7.8); magnitude selection beats refitted random
- Published 2026-12-03

## Activation

remove, compensate, fold, or, factorize, benchmarking, ffn, utility-0.86
