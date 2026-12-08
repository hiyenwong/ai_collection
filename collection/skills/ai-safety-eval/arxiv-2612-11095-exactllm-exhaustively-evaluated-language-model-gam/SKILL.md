---
name: arxiv-2612-11095-exactllm-exhaustively-evaluated-language-model-gam
description: 'ExactLLM: Exhaustively Evaluated Language-Model Games for Benchmarking Shapley Value and Interaction Estimators (arXiv: 2612.11095)'
metadata:
  {
    "arxiv_id": "2612.11095",
    "utility": 0.88,
    "title": "ExactLLM: Exhaustively Evaluated Language-Model Games for Benchmarking Shapley Value and Interaction Estimators",
    "authors": "Oguzhan Katar",
    "url": "https://arxiv.org/abs/2612.11095v1",
    "category": "ai-safety-eval",
    "published": "2026-12-07"
  }
---

# ExactLLM: Exhaustively Evaluated Language-Model Games for Benchmarking Shapley Value and Interaction Estimators

**arXiv ID:** 2612.11095
**Authors:** Oguzhan Katar
**URL:** https://arxiv.org/abs/2612.11095v1
**Utility Score:** 0.88
**Category:** ai-safety-eval
**Published:** 2026-12-07

## Summary

ExactLLM: exact Shapley value/interaction tables of 1960 LLM games for estimator benchmarking.

Abstract: Shapley values and Shapley interactions of large language model (LLM) inputs are computed by estimators that query the model on a few hundred coalitions, yet they are evaluated on games whose exact values are cheap: synthetic sums of unanimity games (SOUM) and a small DistilBERT classifier. We release ExactLLM, the complete value tables of 1,960 games from nine open instruction-tuned LLMs with 1 to 8 billion parameters on four classification tasks, with 12- or 16-word players, and their exact Shapley values, Shapley interaction indices (SII) and Faithful Shapley interaction indices (FSII). With 12 players, LLM games are far less additive than DistilBERT games with a log-odds or 2p-1 value: 11 to 23% of their variance lies in interactions of order four and above, against 3 to 4%, and they need 5 to 15 times as many Fourier coefficients to carry 90% of the variance; the jump-valued game of

## Key Takeaways

- ExactLLM: exact Shapley value/interaction tables of 1960 LLM games for estimator benchmarking.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch ai safety eval.

## References

- arXiv: https://arxiv.org/abs/2612.11095v1
