---
name: scaling-neural-network-verification-with-distributed-αβ
description: "Scaling Neural Network Verification with Distributed $αβ$-CROWN"
tags: [cs.AI, cs.DC]
source: arxiv
arxiv_id: 2612.06067
utility: 0.85
published: 2026-12-03
---

# Scaling Neural Network Verification with Distributed $αβ$-CROWN

**Authors:** 
**Published:** 2026-12-03
**arXiv:** [2612.06067](https://arxiv.org/abs/2612.06067)
**Categories:** cs.AI, cs.DC
**Utility Score:** 0.85

## Abstract

Neural network verification provides formal guarantees on model behavior, yet hard verification problems still take hours to days because state-of-the-art verifiers cannot make effective use of the many GPUs available today. The core components in neural network verifiers, including bound propagation and branch-and-bound, are challenging for scaling: bound propagation produces linear bounds far larger than the network itself, and branch-and-bound explores a search tree that is unpredictable and revealed only at runtime. We present Distributed $αβ$-CROWN, which parallelizes bound propagation across GPUs by bounding objectives, keeps the memory of $α$-CROWN's slope optimization bounded across its dependent bound passes, and scales branch-and-bound with a global search frontier that decouples the order of domains from their data. On 32 NVIDIA B200 GPUs, Distributed $αβ$-CROWN certifies Lyapunov neural controllers about $30\times$ faster, reducing verification time from up to two days to 90 minutes, and accelerates CROWN bound computation on VGGNet by about $27\times$. With eight GPUs, parallel $α$-CROWN certifies five new VGGNet robustness properties on which $α$-CROWN runs out of memory on one GPU. On 24 L40S GPUs, parallel CROWN accelerates bound computation on a 450M-parameter vision-language-action model by $20\times$, certifying that the actions of SmolVLA stay within $2\times10^{-3}$ of their nominal values under $\ell_\infty$ perturbations of radius $10^{-4}$ to the robot

## Key Contributions

- Distributed alpha-beta-CROWN parallelizes bound propagation and branch-and-bound across GPUs with bounded slope-optimization memory; hours->minutes on hard proofs
- Published 2026-12-03

## Activation

scaling, neural, network, verification, with, distributed, αβ, utility-0.85
