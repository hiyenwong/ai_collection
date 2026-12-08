---
name: arxiv-2612-10948-full-parameter-extraction-of-gpt-2
description: 'Full-parameter Extraction of GPT-2 (arXiv: 2612.10948)'
metadata:
  {
    "arxiv_id": "2612.10948",
    "utility": 0.88,
    "title": "Full-parameter Extraction of GPT-2",
    "authors": "Shi Tang, Sunan Wang",
    "url": "https://arxiv.org/abs/2612.10948v1",
    "category": "ai-safety-eval",
    "published": "2026-12-07"
  }
---

# Full-parameter Extraction of GPT-2

**arXiv ID:** 2612.10948
**Authors:** Shi Tang, Sunan Wang
**URL:** https://arxiv.org/abs/2612.10948v1
**Utility Score:** 0.88
**Category:** ai-safety-eval
**Published:** 2026-12-07

## Summary

Full-parameter extraction of GPT-2: 7.5e8 queries, functionally equivalent theft in 15h on one A100.

Abstract: We extract GPT-2 small, with 124 million parameters, twelve blocks, 144 attention heads and \(36{,}864\) GELU neurons, using \(7.5\times10^{8}\) queries and about 15 hours on one NVIDIA A100 GPU. In each query, the attacker chooses the input vectors after the embedding layer and receives the float64 logits at the last position. The extraction is functionally equivalent: it recovers all parameters of the model in canonical form, including the readout for all \(50{,}257\) tokens and all \(1{,}024\) position vectors, with every head and neuron in its correct block. The relative errors of the parameters are at most \(5.5\times10^{-7}\) for the heads and \(8.7\times10^{-5}\) for the neurons. On \(204{,}800\) positions of real text, the extracted model predicts the same next token as GPT-2 small at every position, and the perplexities of the two models, both \(29.02\), differ by a relative \(2

## Key Takeaways

- Full-parameter extraction of GPT-2: 7.5e8 queries, functionally equivalent theft in 15h on one A100.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch ai safety eval.

## References

- arXiv: https://arxiv.org/abs/2612.10948v1
