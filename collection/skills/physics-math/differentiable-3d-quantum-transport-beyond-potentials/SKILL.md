---
name: differentiable-3d-quantum-transport-beyond-potentials
description: "Differentiable 3D Quantum Transport Beyond Potentials"
tags: [cs.LG, cond-mat.mtrl-sci, math.NA]
source: arxiv
arxiv_id: 2612.06186
utility: 0.85
published: 2026-12-03
---

# Differentiable 3D Quantum Transport Beyond Potentials

**Authors:** 
**Published:** 2026-12-03
**arXiv:** [2612.06186](https://arxiv.org/abs/2612.06186)
**Categories:** cs.LG, cond-mat.mtrl-sci, math.NA
**Utility Score:** 0.85

## Abstract

The design variables of a nanoscale electron device are mostly material and geometric: layer thicknesses, alloy compositions and cross-sections. Gradient-based design therefore needs derivatives of the transmission with respect to these quantities, whereas existing differentiable transport solvers act on potentials or tight-binding matrix elements in one, two or atomistic dimensions. We develop a three-dimensional finite-volume NEGF solver whose transmission is differentiated exactly, as a discrete model, with respect to the effective-mass field, the cell widths and interface positions, the lead parameters and the device-lead coupling. Leads whose mass varies across the cross-section are solved exactly and differentiated through Stein equations that diagonalise in a transverse basis. The recursive adjoints need 16 times less memory than automatic differentiation, and all derivatives agree with finite differences. In a resonant-tunnelling nanowire, optimising interface positions outperformed composition-only optimisation in all 20 paired runs. Code and data are available at https://github.com/eshwarRA/diff-negf-3d

## Key Contributions

- Differentiable 3D finite-volume NEGF solver: exact discrete derivatives of transmission w.r.t. geometry/material design variables for quantum device design
- Published 2026-12-03

## Activation

differentiable, 3d, quantum, transport, beyond, potentials, utility-0.85
