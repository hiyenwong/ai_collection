---
name: stochastic-threshold-sampling-of-exponential-family-act
description: "Stochastic threshold sampling of exponential family activations and their gradients for efficient in-memory computing and learning"
tags: [cs.NE, cs.AR, cs.ET, cs.LG]
source: arxiv
arxiv_id: 2612.06739v1
utility: 0.86
published: 2026-12-04
---

# Stochastic threshold sampling of exponential family activations and their gradients for efficient in-memory computing and learning

**Authors:** Vikrant Jaltare, Johannes Leugering, Gert Cauwenberghs
**Published:** 2026-12-04
**arXiv:** [2612.06739v1](https://arxiv.org/abs/2612.06739v1)
**Categories:** cs.NE, cs.AR, cs.ET, cs.LG
**Utility Score:** 0.86

## Abstract

We present a stochastic computing framework to efficiently implement nonlinear neuron activations in mixed-signal hardware using a sampled bipolar state drawn by comparing neuron preactivations to a noisy threshold. In expectation, the nonlinearity in the activation realized by this state converges to the cumulative density function (CDF) of the underlying noise distribution. Leveraging the cumulant identity of exponential family distributions, we show that computing the XOR between successive samples of these bipolar states in expectation yields the exact derivative of the activation, as the product of the cumulative probability and its complement. These samples can thus be combined for inference in the forward direction, and gradient estimation in the back-propagating direction. We demonstrate this Samples-All-the-WaY (SAWY) framework on multi-layer networks with dense linear weights, 

## Key Contributions

- Stochastic threshold sampling realizes exponential-family activations and exact gradients via XOR of bipolar samples - mixed-signal in-memory computing
- Published 2026-12-04

## Activation

stochastic, threshold, sampling, of, exponential, family, act, utility-0.86
