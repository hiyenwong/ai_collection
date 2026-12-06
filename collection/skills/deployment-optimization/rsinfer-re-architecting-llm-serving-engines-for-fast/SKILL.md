---
name: rsinfer-re-architecting-llm-serving-engines-for-fast
description: "RSInfer: Re-architecting LLM Serving Engines for Fast, Safe, and Accountable Self-Improvement"
tags: [cs.DC, cs.AI]
source: arxiv
arxiv_id: 2612.05815
utility: 0.86
published: 2026-12-03
---

# RSInfer: Re-architecting LLM Serving Engines for Fast, Safe, and Accountable Self-Improvement

**Authors:** Tianyuan Wu, Wei Gao, Ruibo Fan, Chaokun Chang...
**Published:** 2026-12-03
**arXiv:** [2612.05815](https://arxiv.org/abs/2612.05815)
**Categories:** cs.DC, cs.AI
**Utility Score:** 0.86

## Abstract

In agent-driven Recursive Self-Improvement (RSI), coding agents iteratively probe, rewrite, and benchmark schedulers, caches, and GPU kernels on a live LLM serving engine every few minutes. Existing engines (vLLM, SGLang, DeepInfer) bind mutable code to context-bound GPU weights, memory pools, communicators, and CUDA graphs, forcing 1-15.5 min restarts across 1-4 GPUs, while in-place patching and host dynamic updaters silently replay stale graphs, deadlock lockstep collectives, or mask bugs behind residual warm state. We present RSInfer, an LLM serving engine re-architected for fast, safe, and accountable RSI. RSInfer keeps early GPU binding on the data plane while turning state ownership, bindings, and identity into statically checked control-plane contracts. A stable, domain-agnostic microkernel decouples resident state units from stateless logic units so all serving code reloads in pl

## Key Contributions

- RSInfer: LLM serving engine re-architected for recursive self-improvement; mutable code decoupled from context-bound GPU state turns 1-15.5 min restarts into fast safe hot-swaps
- Published 2026-12-03

## Activation

rsinfer, re, architecting, llm, serving, engines, for, fast, utility-0.86
