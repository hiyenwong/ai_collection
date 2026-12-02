---
name: beyond-hierarchical-alignment-distilling-teacher
description: "Beyond Hierarchical Alignment: Distilling Teacher Diversity for Brain Visual Dec"
tags: [arxiv, neuroscience]
source: arxiv
arxiv_id: 2611.36444
utility: 0.9
published: 2026-12-02
---

# Beyond Hierarchical Alignment: Distilling Teacher Diversity for Brain Visual Decoding

**Authors:** Dongyang Li, Peng Jiang, Jiayu Zuo, Chen Wei, Mei Wang, Liyuan Wang, Xiaoxuan Jia, Quanying Liu
**Published:** 2026-12-02
**arXiv:** [2611.36444](https://arxiv.org/abs/2611.36444)
**Utility Score:** 0.9
**Category:** neuroscience

## Abstract

Brain decoding typically aligns neural recordings with features from a pretrained vision model. To enrich this target, prior work aligns brain signals to multiple layers of a model, mirroring the visual hierarchy, or fuses features from several models. Both, however, distill into a single target space, whose similarity geometry need not retain the complementary structure that each teacher captures. We introduce BHA (Beyond Hierarchical Alignment) to learn shared brain-visual alignment while composing predictions across distinct visual spaces. BHA jointly learns the brain encoder and the fused visual target, allowing visual supervision to adapt to brain signals. To retain each teacher's structure, teacher-specific readouts additionally predict each teacher's own space. Learned weights compose their matching scores with the shared score, allowing complementary notions of visual similarity to contribute to retrieval. The same brain representation also drives reconstruction through semantic and spatial adapters into a pretrained generator. BHA improves within-subject retrieval on EEG and MEG, with gains persisting under reduced EEG training data.

## Key Points

- BHA: distilling teacher diversity (not single hierarchy target) improves brain visual decoding from neural signals

## Activation

beyond, hierarchical, alignment, distilling, teacher, 2611.36444
