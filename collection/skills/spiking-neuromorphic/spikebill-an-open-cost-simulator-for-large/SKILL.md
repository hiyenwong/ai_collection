---
name: spikebill-an-open-cost-simulator-for-large
description: "SpikeBill: An Open Cost Simulator for Large Spiking Neural Networks on Multi-Chi"
tags: [arxiv, spiking-neuromorphic]
source: arxiv
arxiv_id: 2611.39354
utility: 0.88
published: 2026-12-02
---

# SpikeBill: An Open Cost Simulator for Large Spiking Neural Networks on Multi-Chip Neuromorphic Systems

**Authors:** Hyunseok Oh, Youngki Lee
**Published:** 2026-12-02
**arXiv:** [2611.39354](https://arxiv.org/abs/2611.39354)
**Utility Score:** 0.88
**Category:** spiking-neuromorphic

## Abstract

Spiking neural network (SNN) papers report energy as operation counts times 45 nm per-operation energies, which leaves out weight-memory reads, spike routing, step synchronisation and static power. We present SpikeBill, an open simulator of SNN energy and latency on multi-chip neuromorphic systems; its inputs are the model, its firing rates and a chip file whose values carry sources and, where uncertain, ranges. Summing expected event counts over a core-and-chip mapping instead of simulating spikes, it handles $3.35\times10^{8}$ neurons on 1406 chips in three minutes. On held-out Loihi 1 workloads it matches the event-level simulator SANA-FE within 0.25% in energy; we have no silicon measurements, and our Loihi 2 energies rest on one calibration workload. An estimate from event counts on the fewest chips is 2$\times$ low in energy for a spiking vision transformer whose weight copies spread it over 16$\times$ more chips. Three published spiking transformers would cost at least 10-26$\times$ their reported 45 nm estimates on Loihi 2 under the most favourable assumptions (30-78$\times$ at nominal values), mostly because each synaptic event reads its weight from on-chip memory.

## Key Points

- SpikeBill: open energy/latency simulator for large SNNs on multi-chip neuromorphic hardware

## Activation

spikebill, an, open, cost, simulator, for, large, 2611.39354
