---
name: lightdecision-1-an-open-vocabulary-probabilistic-multimodal-decision
description: "LightDecision-1: An Open-Vocabulary Probabilistic ..."
tags: [cs.LG, cs.CL, cs.CV]
source: arxiv
arxiv_id: 2611.37375v1
utility: 0.9
published: 2026-11-27
---

# LightDecision-1: An Open-Vocabulary Probabilistic Multimodal Decision Model

**Authors:** LightDecision-1 Team,  :, Junhao Shen, Mingqi Gao, Zishan Xu...
**Published:** 2026-11-27
**arXiv:** [2611.37375v1](https://arxiv.org/abs/2611.37375v1)
**Categories:** cs.LG, cs.CL, cs.CV
**Utility Score:** 0.9

## Abstract

A visual agent acts on what it sees, and needs to observe at each step to make fast and scene-grounded decisions. However, existing System-1 decision models risk disrupting visual-semantic representations through reused vocabulary tokens, struggle to capture option interactions without order sensitivity, and scale poorly to large option sets. Thus, we introduce LightDecision-1, a family of 4B and 27B open-vocabulary multimodal System-1 decision models that produce a probability distribution over a variable set of natural-language options in a single forward pass. These options can describe actions or answers. Specifically, the backbone encodes each option in a separate branch that shares the same multimodal state and query. A permutation-equivariant attention head compares options jointly so that reordering the options preserves the probability assigned to each one. During the post-training phase, we first apply supervised fine-tuning on hard and soft labels to establish the decision format. Then, we apply reinforcement learning for calibrated decisions with unbiased gradient estimates, sampling multiple options in parallel to improve calibration and training efficiency. Extensive experiments show strong results at both scales. Notably, the 27B model achieves 41.33% progress on GameWorld and 48.67% success on EmbodiedBench-Habitat, exceeding the strongest baselines by 5.3 and 1.3 points. Further analyses confirm sub-second latency, superior calibration, order invariance, acti

## Key Contributions

- Novel research in cs.LG, cs.CL
- Published 2026-11-27

## Activation

lightdecision, openvocabulary, probabilistic, multimodal, decision, model
