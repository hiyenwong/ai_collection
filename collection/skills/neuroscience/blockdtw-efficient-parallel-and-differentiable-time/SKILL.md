---
name: blockdtw-efficient-parallel-and-differentiable-time
description: "BlockDTW: Efficient, Parallel and Differentiable Time-Series Alignment for Neura"
tags: [arxiv, neuroscience]
source: arxiv
arxiv_id: 2612.02276
utility: 0.87
published: 2026-12-02
---

# BlockDTW: Efficient, Parallel and Differentiable Time-Series Alignment for Neural Learning Systems

**Authors:** Alberto Zancanaro, Leonardo Badia, Giulia Cisotto
**Published:** 2026-12-02
**arXiv:** [2612.02276](https://arxiv.org/abs/2612.02276)
**Utility Score:** 0.87
**Category:** neuroscience

## Abstract

Dynamic Time Warping (DTW) is a cornerstone technique for measuring similarity between time-series under temporal distortions, but its quadratic time and space complexity limits scalability, real-time deployment, and its use as a loss function in neural networks. Existing approximations often trade off accuracy, differentiability, or computational efficiency. We introduce BlockDTW, a block-wise, differentiable temporal-alignment loss that partitions time-series into non-overlapping segments, computes local alignments independently, and aggregates them into a global objective compatible with gradient-based optimization. By constraining the admissible warping paths to block junctions (\emph{islands}), BlockDTW reduces complexity from $\mathcal{O}(N^2)$ to $\mathcal{O}(bN)$, and its parallel implementation processes blocks concurrently. We evaluate BlockDTW on three tasks: (i) similarity measurement and alignment of synthetic frequency-varying sinusoids, (ii) time-series prediction with feedforward networks on the Trace dataset and $73$ UCR Archive datasets, and (iii) training a deep model (hvEEGNet) for high-fidelity reconstruction of multichannel EEG signals.

## Key Points

- BlockDTW: parallel differentiable block-wise time-series alignment usable as a neural loss

## Activation

blockdtw, efficient, parallel, and, differentiable, time, 2612.02276
