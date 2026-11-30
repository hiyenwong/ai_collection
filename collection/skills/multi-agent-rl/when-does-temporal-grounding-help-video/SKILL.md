---
name: when-does-temporal-grounding-help-video
description: "When Does Temporal Grounding Help Video Reasoning?..."
tags: [cs.CV, cs.AI]
source: arxiv
arxiv_id: 2611.37452v1
utility: 0.85
published: 2026-11-27
---

# When Does Temporal Grounding Help Video Reasoning?

**Authors:** Yan Shu, Thomas De Min, Moreno D'Incà, Massimiliano Mancini, Paolo Rota
**Published:** 2026-11-27
**arXiv:** [2611.37452v1](https://arxiv.org/abs/2611.37452v1)
**Categories:** cs.CV, cs.AI
**Utility Score:** 0.85

## Abstract

Temporally Grounded Reasoning (TGR) models first predict the video spans that support their answer, and then answer the question. Whether the answer actually depends on these spans is still unclear, and existing benchmarks were not designed to measure this dependence, which we call grounding reliance. We study this by introducing ReliaNeedle, a controlled needle-in-a-haystack benchmark whose answers require the visual evidence inside the annotated span. To measure reliance without ground-truth span annotations, we introduce ReGAP, which compares the confidence change after deleting the predicted span with that after deleting equally long random segments, and validate it on ReliaNeedle. Despite strong results on standard metrics, most TGR models rely on their predicted spans less than their pretrained backbones do. We trace this weakness to training data and recipes. For the data, we introduce RelyGen to annotate VideoQA pairs with correctly located, necessary evidence spans; training on just 20k such samples more than doubles ReGAP. Our training analysis shows that supervised initialization is needed to couple answering with localization. Subsequent reinforcement learning with a grounding-only reward improves both reliance and accuracy, whereas rewarding answers erodes reliance. Finally, better temporal grounding improves accuracy only for high-reliance models, showing that temporal grounding helps video reasoning only when the answer relies on it.

## Key Contributions

- Novel research in cs.CV, cs.AI
- Published 2026-11-27

## Activation

when, does, temporal, grounding, help, video, reasoning
