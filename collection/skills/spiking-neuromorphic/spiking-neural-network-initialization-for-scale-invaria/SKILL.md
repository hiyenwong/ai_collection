---
name: spiking-neural-network-initialization-for-scale-invaria
description: "Spiking neural network initialization for scale-invariant stabilization at any spike rate"
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.07709v1
utility: 0.87
published: 2026-12-04
---

# Spiking neural network initialization for scale-invariant stabilization at any spike rate

**Authors:** Reinier Willem Vos, Aurora Micheli, Nergis Tomen, Christophe De Wagter...
**Published:** 2026-12-04
**arXiv:** [2612.07709v1](https://arxiv.org/abs/2612.07709v1)
**Categories:** cs.AI
**Utility Score:** 0.87

## Abstract

Parameter initialization shapes training dynamics, convergence, and performance in neural networks. In spiking neural networks (SNNs), analytical initialization is complicated by three additional mechanisms -- binary spike outputs, temporal recurrence (leak), and reset-induced drops in membrane potential -- which together suppress activity propagation known as spike-rate collapse: (1) over time, where recurrence and reset reduce individual neurons' firing rate, and (2) across depth, where deficits in upstream activity compromise downstream layers. Prior initialization methods address only subsets of these challenges. We derive closed-form weight and bias distributions that jointly account for temporal recurrence, refractory reset, and signal propagation across depth. Our Closed-Form Stable (CFS) method is data-agnostic: it requires only the architecture and neuron hyperparameters. Our de

## Key Contributions

- Analytical SNN initialization stabilizes scale-invariant propagation at any spike rate, fixing temporal and depth-wise spike-rate collapse from spikes+leak+reset
- Published 2026-12-04

## Activation

spiking, neural, network, initialization, for, scale, invaria, utility-0.87
