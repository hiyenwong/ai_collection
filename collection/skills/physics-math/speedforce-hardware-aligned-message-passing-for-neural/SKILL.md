---
name: speedforce-hardware-aligned-message-passing-for-neural
description: "SpeedForce: Hardware-Aligned Message Passing for Neural Network Interatomic Potentials"
tags: [cs.LG]
source: arxiv
arxiv_id: 2612.04770
utility: 0.85
published: 2026-12-03
---

# SpeedForce: Hardware-Aligned Message Passing for Neural Network Interatomic Potentials

**Authors:** Matthew Raffel, Alex Mote, Aaron Goyal, Lizhong Chen
**Published:** 2026-12-03
**arXiv:** [2612.04770](https://arxiv.org/abs/2612.04770)
**Categories:** cs.LG
**Utility Score:** 0.85

## Abstract

We introduce SpeedForce, a highly efficient neural network interatomic potential (NNIP) for molecular dynamics that is up to $72.7\times$ faster at calculating energies and atomic forces than leading NNIPs, with comparable or better accuracy. Molecular dynamics is widely used in chemistry, materials science, and biophysics. Its repeated evaluation of energies and forces makes per-evaluation cost critical. In NNIPs, this cost is dominated by message passing, which often generates large intermediate per-edge tensors. Writing and rereading these tensors in global memory for aggregation can create a major memory bottleneck. SpeedForce addresses this bottleneck by reducing global memory traffic during message passing and differentiation. Its message-passing block performs dense feature projections once per atom, requiring only simple pairwise operations per message. Messages can then be accum

## Key Contributions

- SpeedForce: hardware-aligned message passing makes NN interatomic potentials up to 72.7x faster at energies/forces with comparable accuracy
- Published 2026-12-03

## Activation

speedforce, hardware, aligned, message, passing, for, neural, utility-0.85
