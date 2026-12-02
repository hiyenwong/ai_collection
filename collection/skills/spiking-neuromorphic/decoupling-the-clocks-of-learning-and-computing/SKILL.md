---
name: decoupling-the-clocks-of-learning-and-computing
description: "Decoupling the clocks of learning and computing in spiking neural networks"
tags: [arxiv, spiking-neuromorphic]
source: arxiv
arxiv_id: 2611.34381
utility: 0.9
published: 2026-12-02
---

# Decoupling the clocks of learning and computing in spiking neural networks

**Authors:** Michalis Pagkalos, Panayiota Poirazi
**Published:** 2026-12-02
**arXiv:** [2611.34381](https://arxiv.org/abs/2611.34381)
**Utility Score:** 0.9
**Category:** spiking-neuromorphic

## Abstract

Biological intelligence thrives on minimal power despite its noisy, imperfect components, with neurons that communicate through voltage spikes. Brain-inspired computing seeks to bring such efficiency to real devices, which requires training methods tailored to them. The standard way to train spiking neural networks, backpropagation through time, computes weight updates through every step of a simulated device, so faithful or long simulations can make training costly and unstable. Here we show that spiking networks can learn reliably and efficiently by decoupling the clock of learning from that of computing. Our method, ChronoProp, calculates weight updates from each neuron's spike counts in fixed time bins using its measured input-output function. Compared with backpropagation through time, ChronoProp reaches similar accuracy in image classification, with about 3 times less training time and 20 times less memory at the finest timestep tested, and up to 10 times fewer spikes.

## Key Points

- Decouples learning clock from inference clock in SNNs so BPTT need not simulate every device step

## Activation

decoupling, the, clocks, of, learning, and, computing, 2611.34381
