---
name: arxiv-2612-11346-cd1-reinforcing-causal-diffusion-language-models-w
description: 'cd1: Reinforcing Causal Diffusion Language Models with Exact Likelihood Policy Optimization over Contiguous Parallel Decoding (arXiv: 2612.11346)'
metadata:
  {
    "arxiv_id": "2612.11346",
    "utility": 0.88,
    "title": "cd1: Reinforcing Causal Diffusion Language Models with Exact Likelihood Policy Optimization over Contiguous Parallel Decoding",
    "authors": "Qi He, Yiyang Fang, Minghao Liu, Guanyu Jiang, Zhennan Shen...",
    "url": "https://arxiv.org/abs/2612.11346v1",
    "category": "multi-agent-rl",
    "published": "2026-12-07"
  }
---

# cd1: Reinforcing Causal Diffusion Language Models with Exact Likelihood Policy Optimization over Contiguous Parallel Decoding

**arXiv ID:** 2612.11346
**Authors:** Qi He, Yiyang Fang, Minghao Liu, Guanyu Jiang, Zhennan Shen...
**URL:** https://arxiv.org/abs/2612.11346v1
**Utility Score:** 0.88
**Category:** multi-agent-rl
**Published:** 2026-12-07

## Summary

cd1: exact likelihood policy optimization for causal diffusion LMs over contiguous parallel decoding.

Abstract: Causal diffusion language models (DLMs) combine the parallel decoding of diffusion with the tractability of autoregressive models. However, existing practice largely inherits its decoding order and reinforcement learning (RL) objective from bidirectional DLMs, leaving principles specific to the causal setting underexplored. We show that the confidence-based arbitrary order adopted from bidirectional DLMs is harmful, as it lets the model commit leap tokens before the context on their left is decided, and it lowers accuracy, exploration capability and decoding speed at inference. Decoding in the sequential order, in which every pass commits a contiguous run of tokens, removes leap tokens while keeping parallel commits and raises average code accuracy from 53.7% to 63.9%. We further show that under this contiguous parallel decoding the likelihood of a decoding trajectory can be computed exa

## Key Takeaways

- cd1: exact likelihood policy optimization for causal diffusion LMs over contiguous parallel decoding.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch multi agent rl.

## References

- arXiv: https://arxiv.org/abs/2612.11346v1
