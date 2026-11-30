---
name: reconciling-conflicting-signals-in-llm-post-training
description: "Reconciling Conflicting Signals in LLM Post-Traini..."
tags: [cs.CL, cs.AI]
source: arxiv
arxiv_id: 2611.37385v1
utility: 0.85
published: 2026-11-27
---

# Reconciling Conflicting Signals in LLM Post-Training

**Authors:** Zhouyang Yu, Shiqi Liu, Zeyu He, Feihong Zhang, Jing Su...
**Published:** 2026-11-27
**arXiv:** [2611.37385v1](https://arxiv.org/abs/2611.37385v1)
**Categories:** cs.CL, cs.AI
**Utility Score:** 0.85

## Abstract

Training a language model on its own responses can exploit three complementary signals: a response-level verifier outcome, a token-level teacher-student discrepancy, and a teacher-adaptation signal induced by post-training. However, these signals differ in scale and can prescribe conflicting update directions, making their joint integration challenging. We introduce MOPA (Multi-Signal Optimization with Probabilistic Advantage), the first three-signal fusion framework. MOPA maps each raw signal to a comparable probability of the true advantage being positive. Joint Bayesian inference from all observed signals then yields a posterior mean direction that serves as the surrogate advantage. The resulting fusion behavior interpolates between majority voting and weighted linear aggregation. This flexibility mitigates scale dominance while preserving signal strength for conflict resolution. Experiments on mathematical and code reasoning show that MOPA improves teacher-normalized aggregate performance over strong on-policy distillation baselines across same-size, size-mismatched, and multi-teacher settings.

## Key Contributions

- Novel research in cs.CL, cs.AI
- Published 2026-11-27

## Activation

reconciling, conflicting, signals, posttraining
