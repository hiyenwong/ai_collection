---
name: local-credit-assignment-through-short-term-synaptic
description: "Local credit assignment through short-term synapti..."
tags: [q-bio.NC, cs.NE]
source: arxiv
arxiv_id: 2611.41080v1
utility: 0.91
published: 2026-11-30
---

# Local credit assignment through short-term synaptic states in spiking networks

**Authors:** Mauricio A. Diaz, Janina Hesse
**Published:** 2026-11-30
**arXiv:** [2611.41080v1](https://arxiv.org/abs/2611.41080v1)
**Categories:** q-bio.NC, cs.NE
**Utility Score:** 0.91

## Abstract

Short-term synaptic plasticity (STP) gives spiking networks a memory, because the transient state of a synapse retains a trace of past spikes. To use this memory for a task with delayed outcomes, learning must propagate errors through these synaptic states. The gradient computed by backpropagation through time (BPTT) includes this path, whereas eligibility propagation (e-prop), a local approximation of it, omits it. E-prop can learn to read a synaptic memory, through the synaptic release in its eligibility trace, but not to write it. From an exact factorisation of the gradient, we derive STP-extended e-prop (STPx e-prop), which preserves the sensitivity of outgoing synaptic states exactly, as a second eligibility trace, and approximates the associated credit as e-prop does, with random feedback of which the new trace uses only the sign. The resulting rule combines locally computed traces with broadcast output errors and requires no weight transport. On delayed association without an initial cue preference, STPx e-prop achieves a test accuracy of 0.95 (BPTT 0.96), whereas e-prop and BPTT without this path remain at chance. On delayed XOR, it achieves 0.96 (BPTT 0.99), where e-prop also remains at chance, and on evidence accumulation it outperforms e-prop by 0.12-0.13. These results show that spiking networks can learn to write task-relevant information into short-term synaptic memory using local signals, as neuromorphic on-chip learning requires.

## Key Contributions

- Novel research in q-bio.NC, cs.NE
- Published 2026-11-30

## Activation

local, credit, assignment, through, shortterm, synaptic, states, spiking, networks
