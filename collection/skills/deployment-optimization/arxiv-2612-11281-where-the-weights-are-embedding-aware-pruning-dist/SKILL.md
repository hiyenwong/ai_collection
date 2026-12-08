---
name: arxiv-2612-11281-where-the-weights-are-embedding-aware-pruning-dist
description: 'Where the Weights Are: Embedding-Aware Pruning, Distillation, and Quantization of BiLSTM Sentiment Classifiers for CPU Deployment (arXiv: 2612.11281)'
metadata:
  {
    "arxiv_id": "2612.11281",
    "utility": 0.85,
    "title": "Where the Weights Are: Embedding-Aware Pruning, Distillation, and Quantization of BiLSTM Sentiment Classifiers for CPU Deployment",
    "authors": "Dharmendra Singh Chaudhary, Bipin Kumar Marasini, Kohinoor Dallakoti, Ramesh Kathayat, Binod Sapkota",
    "url": "https://arxiv.org/abs/2612.11281v1",
    "category": "deployment-optimization",
    "published": "2026-12-07"
  }
---

# Where the Weights Are: Embedding-Aware Pruning, Distillation, and Quantization of BiLSTM Sentiment Classifiers for CPU Deployment

**arXiv ID:** 2612.11281
**Authors:** Dharmendra Singh Chaudhary, Bipin Kumar Marasini, Kohinoor Dallakoti, Ramesh Kathayat, Binod Sapkota
**URL:** https://arxiv.org/abs/2612.11281v1
**Utility Score:** 0.85
**Category:** deployment-optimization
**Published:** 2026-12-07

## Summary

Embedding-aware pruning/distillation/quantization of BiLSTM classifiers for CPU edge deployment.

Abstract: Deep learning models perform well across many tasks, but they are computationally heavy and memory-hungry, which makes them difficult to deploy on edge devices such as phones and embedded boards. Model compression aims to make these models smaller and faster while keeping nearly the same accuracy, through pruning, knowledge distillation, and quantization. However, these techniques are usually evaluated in isolation and judged by proxies such as sparsity rather than by the file size and latency that deployment depends on. In this paper, we build a complete compression pipeline and evaluate it end to end, using sentiment analysis as the test case: a BiLSTM classifier with 1.45 million parameters, 88 percent of them in a word-embedding table, trained on two million Amazon reviews. Under one controlled protocol, we compare lottery-ticket pruning, five embedding-compression strategies, three 

## Key Takeaways

- Embedding-aware pruning/distillation/quantization of BiLSTM classifiers for CPU edge deployment.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch deployment optimization.

## References

- arXiv: https://arxiv.org/abs/2612.11281v1
