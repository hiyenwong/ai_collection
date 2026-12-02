---
name: the-cross-entropy-gap-scaling-laws-for-sign
description: "The Cross-Entropy Gap: Scaling Laws for Sign Descent and Gradient Descent"
tags: [arxiv, general-ml]
source: arxiv
arxiv_id: 2612.02334
utility: 0.88
published: 2026-12-02
---

# The Cross-Entropy Gap: Scaling Laws for Sign Descent and Gradient Descent

**Authors:** Adélie Benhaim, Francis Bach, Frederik Kunstner
**Published:** 2026-12-02
**arXiv:** [2612.02334](https://arxiv.org/abs/2612.02334)
**Utility Score:** 0.88
**Category:** general-ml

## Abstract

Adam is currently one of the most used optimizers in deep learning, yet our understanding of why it performs well is incomplete. We investigate a simple setting, but one that is rich enough to explain the key advantage of sign-like algorithms such as Adam in the presence of heavy-tailed data. We study gradient descent and sign descent, as a simplified form of Adam, on a linear bigram model with Zipfian token frequencies, $\pi_k \propto 1/k$ for the $k$-th token, using the cross-entropy loss. Although widely used in practice, the cross-entropy loss remains hard to analyze in theory and exact asymptotic results are rare outside restrictive settings. To address this, we introduce a two-stage reduction of independent interest: gradient descent can be approximated by gradient flow despite a diverging step-size, and this flow can be approximated by an exponential flow which decouples the coordinates and allows closed-form trajectories. For sign descent, we use a fixed step-size that balances fast initial progress and small oscillations near the minimum, and simplify the analysis by modeling the oscillations as independent uniform variables, which matches experimental results.

## Key Points

- Cross-entropy gap scaling laws explain why sign descent (Adam) beats gradient descent on heavy-tailed data

## Activation

the, cross, entropy, gap, scaling, laws, for, sign, 2612.02334
