---
name: lethe-a-physics-initialized-state-space-policy-for-clos
description: "Lethe: A Physics-Initialized State-Space Policy for Closed-Loop Propofol Anesthesia"
tags: [cs.LG, eess.SY]
source: arxiv
arxiv_id: 2612.07308v1
utility: 0.86
published: 2026-12-04
---

# Lethe: A Physics-Initialized State-Space Policy for Closed-Loop Propofol Anesthesia

**Authors:** Ranan Venancio, Luís Conde Bento, Lio Gonçalves, Teresa Mendonça
**Published:** 2026-12-04
**arXiv:** [2612.07308v1](https://arxiv.org/abs/2612.07308v1)
**Categories:** cs.LG, eess.SY
**Utility Score:** 0.86

## Abstract

Learned controllers for closed-loop anesthesia are often compared with model-based baselines that lack information the learned policy exploits implicitly, such as a model of the monitor delay. We ask where learning still adds value once that information is supplied. A recurrent policy is trained through a differentiable simulation of BIS-guided propofol infusion over a randomized patient population and compared on the same simulated patients with a ladder of model-based controllers given progressively more information, from a delay model and nonlinear MPC to the patient's covariates. The learned policy has the lowest overall cost; its relative gain is largest in maintenance, where its tracking error is 19% lower than that of a delay-aware multiple-model unscented Kalman filter. The patient's covariates remove about half of its advantage; the rest lies in tracking potency changes and comb

## Key Contributions

- Lethe: physics-initialized state-space policy for closed-loop propofol anesthesia isolates where learning adds value over model-based MPC ladders
- Published 2026-12-04

## Activation

lethe, a, physics, initialized, state, space, policy, for, clos, utility-0.86
