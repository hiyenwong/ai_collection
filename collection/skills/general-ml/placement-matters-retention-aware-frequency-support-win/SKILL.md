---
name: placement-matters-retention-aware-frequency-support-win
description: "Placement Matters: Retention-Aware Frequency-Support Windows for Fourier-Domain Parameter-Efficient Fine-Tuning"
tags: [cs.CL, cs.LG]
source: arxiv
arxiv_id: 2612.05180
utility: 0.85
published: 2026-12-03
---

# Placement Matters: Retention-Aware Frequency-Support Windows for Fourier-Domain Parameter-Efficient Fine-Tuning

**Authors:** Likhith Gopisetty
**Published:** 2026-12-03
**arXiv:** [2612.05180](https://arxiv.org/abs/2612.05180)
**Categories:** cs.CL, cs.LG
**Utility Score:** 0.85

## Abstract

Parameter-efficient fine-tuning adapts a pretrained model to a new task while keeping its weights frozen, but the adapted model can still lose behavior it had on its pretraining distribution. Fourier-domain adapters such as FourierFT learn a small set of discrete Fourier transform (DFT) coefficients and reconstruct the weight update with an inverse 2-D DFT. They usually choose the learnable frequency locations uniformly at random over the whole frequency grid, or bias them using downstream accuracy alone. We ask a narrower question: at a fixed coefficient budget, does where the learnable coefficients are allowed to live affect how much pretrained behavior is degraded? We restrict the learnable coefficients to a frequency-support window, defined as a Cartesian product of circularly wrapped intervals around a configurable center frequency, and sample a fixed number of coordinates from it w

## Key Contributions

- Placement matters in FourierFT: retention-aware frequency-support windows beat uniformly random DFT coefficient selection at a fixed budget
- Published 2026-12-03

## Activation

placement, matters, retention, aware, frequency, support, win, utility-0.85
