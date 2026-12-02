---
name: poetics-a-unified-training-framework-for-generative
description: "Poetics: A Unified Training Framework for Generative Patient Models"
tags: [arxiv, healthcare-bio]
source: arxiv
arxiv_id: 2612.01795
utility: 0.88
published: 2026-12-02
---

# Poetics: A Unified Training Framework for Generative Patient Models

**Authors:** Youcheng Li, Xiaoyan Liu, Zican Hu, Zhi Wang, Zhiyong Wang, Linglong Qian, Zina Ibrahim, Richard J. B. Dobson, Binbin Bie, Fa Tian, Binbin Su, Min Zha
**Published:** 2026-12-02
**arXiv:** [2612.01795](https://arxiv.org/abs/2612.01795)
**Utility Score:** 0.88
**Category:** healthcare-bio

## Abstract

Estimating an individual's clinical course requires inferring unobserved findings from incomplete records, forecasting future states, and revising predictions as new results arrive. Language models can unify clinical histories and laboratory panels in one sequence, but calibrating multivariate uncertainty and updating coupled predictions remain central challenges. Here we introduce Poetics, a unified training framework in which a single generative patient model completes missing observations, forecasts subsequent outcomes, and updates predictions as new evidence arrives. Our Trajectory-to-Distribution Training procedure proceeds in three stages: State Pretraining (S-PT) on longitudinal records, scenario output alignment, and outcome-based distribution optimization via group-relative policy optimization (GRPO). In held-out UK Biobank participants, the S-PT checkpoint achieved a 365-day macro AUROC of 0.8315 across diagnosis and medication records, compared with 0.8156 for histogram gradient boosting. On an external MIMIC-IV cohort of 512 patients, the final Poetics model reduced same-visit panel completion CRPS by 0.0570 relative to the scenario-aligned S-PT reference (95% CI, 0.

## Key Points

- Poetics: unified training of generative patient models with calibrated multivariate clinical uncertainty

## Activation

poetics, a, unified, training, framework, for, generative, 2612.01795
