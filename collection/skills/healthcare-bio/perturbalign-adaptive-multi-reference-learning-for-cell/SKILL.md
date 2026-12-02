---
name: perturbalign-adaptive-multi-reference-learning-for-cell
description: "PerturbAlign: Adaptive Multi-Reference Learning for Cell Perturbation Response P"
tags: [arxiv, healthcare-bio]
source: arxiv
arxiv_id: 2612.01864
utility: 0.86
published: 2026-12-02
---

# PerturbAlign: Adaptive Multi-Reference Learning for Cell Perturbation Response Prediction with LLMs

**Authors:** Jie Deng, Dan Liu, Libo Zhang
**Published:** 2026-12-02
**arXiv:** [2612.01864](https://arxiv.org/abs/2612.01864)
**Utility Score:** 0.86
**Category:** healthcare-bio

## Abstract

Cell perturbation response prediction asks how gene expression changes after a genetic or chemical intervention. LLM-based methods cast this task as conditional gene-sequence generation, but destructive transcriptomic profiling yields independently sampled control and perturbed populations without observed cell-level counterfactual pairs. Fixing one randomly sampled, condition-matched response for each control turns an arbitrary correspondence into token-level supervision, introducing pairing bias. We introduce PerturbAlign, a multi-reference learning framework for LLM-based gene-sequence training on unpaired perturbation data. Dynamic Matching adaptively updates supervised fine-tuning targets through confidence-gated balanced matching, while a multi-reference reward evaluates each Group Relative Policy Optimization (GRPO) rollout against multiple condition-matched references. Across sci-Plex3 and LINCS L1000, PerturbAlign improves Kendall correlation by 8.7 percentage points and reduces MMD by 0.074 on average across out-of-distribution (OOD) evaluations relative to Random-pairing SFT. Its multi-reference reward also consistently outperforms its single-reference counterpart.

## Key Points

- PerturbAlign: multi-reference learning for cell perturbation response prediction with LLMs

## Activation

perturbalign, adaptive, multi, reference, learning, for, cell, 2612.01864
