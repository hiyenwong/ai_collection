---
name: model-capacity-and-the-limits-of
description: "Model Capacity and the Limits of Reconstruction Me..."
tags: [eess.SP, cs.LG]
source: arxiv
arxiv_id: 2611.37317v1
utility: 0.99
published: 2026-11-27
---

# Model Capacity and the Limits of Reconstruction Metrics in ECG and sEMG Denoising

**Authors:** Jasmeet Singh Bindra, Siddharth Panwar
**Published:** 2026-11-27
**arXiv:** [2611.37317v1](https://arxiv.org/abs/2611.37317v1)
**Categories:** eess.SP, cs.LG
**Utility Score:** 0.99

## Abstract

Deep neural denoisers for electrocardiography (ECG) and surface electromyography (sEMG) vary widely in parameter count, yet evaluations rarely isolate model capacity or establish whether reconstruction metrics predict downstream utility. Holding a depthwise-separable convolutional backbone and training recipe fixed, we sweep capacity across 392-40,262 parameters for ECG and 392-153,718 for sEMG alongside controlled baselines, conditional diffusion, noise-pool and budget controls, and hierarchical downstream evaluation across seven clinical ECG and sEMG cohorts. On beat-based ECG, correlation peaks at 3.2K-6.5K parameters and declines at 40.3K, with nested noise-pool restrictions indicating sensitivity to limited training-noise diversity; conversely, continuous-window mixed-noise ECG improves monotonically to 40.3K parameters. On sEMG, correlation shows diminishing returns beyond 3.2K parameters, whereas signal-to-distortion ratio (SDR) and mean-frequency error improve to 153.7K parameters for power-line interference and exhibit an optimization confound for cardiac interference. Downstream ECG gains on unmodified clinical recordings are modest and classifier- and cohort-dependent (aiding deterministic pipelines on PTB-XL and CinC 2017, with no supported gain for xresnet1d101 or CPSC2018). Under synthetic sEMG contamination at -10 dB signal-to-noise ratio (SNR), denoising improves gesture accuracy by 6.9-16.2 percentage points while satisfying non-inferiority on real GRABMyo re

## Key Contributions

- Novel research in eess.SP, cs.LG
- Published 2026-11-27

## Activation

model, capacity, limits, reconstruction, metrics, semg, denoising
