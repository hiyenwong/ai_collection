---
name: belay-that-token-free-spatial-priors-for
description: "Belay That Token: Free Spatial Priors for Semi-Supervised Hierarchical Multi-Label Classification"
tags: [cs.CV, cs.LG]
source: arxiv
arxiv_id: 2612.05239
utility: 0.85
published: 2026-12-03
---

# Belay That Token: Free Spatial Priors for Semi-Supervised Hierarchical Multi-Label Classification

**Authors:** Dubravko Ćulibrk, Nikola Marić, Filip Josifljević, Boshko Koloski...
**Published:** 2026-12-03
**arXiv:** [2612.05239](https://arxiv.org/abs/2612.05239)
**Categories:** cs.CV, cs.LG
**Utility Score:** 0.85

## Abstract

Multi-label classifiers typically assign each class its own token or query that attends over image patches, a design meant to let each class look at its own evidence. We show that in semi-supervised training scenario, typical in hierarchical multi-label classification this does not happen: without spatial supervision, the class tokens of a vision transformer collapse onto one attention map. This collapse is not caused by the classifier head, attention sinks or token initialisation. To address this deficiency we propose to ground the tokens. A training-free open-vocabulary segmenter marks, offline and without annotation, roughly where each class appears in every training image, labeled or not, and each class token's attention is trained to follow that map. The prior is used only during training, so inference costs nothing extra, and a constraint layer keeps predictions consistent with the

## Key Contributions

- Class tokens collapse onto one attention map in semi-supervised hierarchical multi-label ViTs; grounding tokens with open-vocabulary segments restores per-class evidence
- Published 2026-12-03

## Activation

belay, that, token, free, spatial, priors, for, utility-0.85
