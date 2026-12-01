---
name: knowing-is-not-using-controlling-reactivity
description: "Knowing is not using: controlling reactivity in a ..."
tags: [cs.LG]
source: arxiv
arxiv_id: 2611.41293v1
utility: 0.85
published: 2026-11-30
---

# Knowing is not using: controlling reactivity in a repeated trust game

**Authors:** Veronica Sanz
**Published:** 2026-11-30
**arXiv:** [2611.41293v1](https://arxiv.org/abs/2611.41293v1)
**Categories:** cs.LG
**Utility Score:** 0.85

## Abstract

An internal representation can track a changing environment accurately without driving a commensurate change in behavior. Here, we demonstrate this decoupling in a repeated trust game and show how targeted interventions increase behavioral reactivity by unlocking the policy's use of that latent information. Specifically, we train a small language model via reinforcement learning to play a 20-round repeated trust game with a hidden, switching partner type. While reward training aligns linear readouts of internal activations with the exact Bayesian posterior, the policy's behavioral reactivity depends strongly on the volatility of the training environment. Agents trained on stationary partners exhibit strong hysteresis (lock-in) following a mid-game partner switch, even though their residual stream tracks the new partner type nearly as accurately as agents trained on switching partners ($0.84$ vs. $0.86$ normalized decoder response). We map the policy's choice dynamics onto a one-parameter constant-hazard Bayesian filter, in which an effective hazard rate $\hat{h}$ sets a saturation ceiling $\pm \ln[(1-h)/h]$ on accumulated log-odds, bounding the memory timescale of past evidence. Across 25 agents trained at five hazard rates, the inferred $\hat{h}$ increases monotonically with $h_{\mathrm{train}}$ in every seed, though nonlinearly. By varying how often partners switch during training, we tune how readily the learned policy responds to new evidence. Training volatility thus act

## Key Contributions

- Novel research in cs.LG
- Published 2026-11-30

## Activation

knowing, controlling, reactivity, repeated, trust, game
