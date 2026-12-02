---
name: model-predictive-control-with-spatial-semantic-pointers
description: "Model Predictive Control with Spatial Semantic Pointers"
tags: [arxiv, signal-control-systems]
source: arxiv
arxiv_id: 2612.02137
utility: 0.88
published: 2026-12-02
---

# Model Predictive Control with Spatial Semantic Pointers

**Authors:** Jens Egholm Pedersen, Graeme Damberger, Chris Eliasmith, Peter Michael Furlong
**Published:** 2026-12-02
**arXiv:** [2612.02137](https://arxiv.org/abs/2612.02137)
**Utility Score:** 0.88
**Category:** signal-control-systems

## Abstract

Model-predictive control (MPC) requires repeated path integral evaluation, which is computationally expensive and difficult to parallelize on conventional hardware. Prior neuromorphic approaches to MPC accelerate the optimization step directly, but remain limited to convex, quadratic cost functions. Vector symbolic algebras (VSAs) provide a structured, high-dimensional representation that linearizes cost evaluation into a single inner product, replacing sequential trajectory integration with a learned linear map. Candidate trajectory evaluation is trivially batched in VSA space, reducing to a single matrix-vector product. We demonstrate that both the trajectory prediction and cost evaluation can be expressed in VSA space using a neural network, achieving a $1.5$--$1.9\times$ speedup over forward-simulation when candidates are evaluated sequentially and a $4.0$--$7.3\times$ speedup over an equally batched forward simulation pipeline on a GPU, at a measurable cost in control quality, tested on pendulum and skid-steer navigation tasks.

## Key Points

- MPC with spatial semantic pointers: VSA linearizes path-integral cost evaluation for neuromorphic MPC

## Activation

model, predictive, control, with, spatial, semantic, pointers, 2612.02137
