---
name: neuronspark-vision-parameter-matched-spiking-visual-tow
description: "NeuronSpark-Vision: Parameter-Matched Spiking Visual Towers for Frozen Multimodal Models"
tags: [cs.CV, cs.AI]
source: arxiv
arxiv_id: 2612.06681v1
utility: 0.87
published: 2026-12-04
---

# NeuronSpark-Vision: Parameter-Matched Spiking Visual Towers for Frozen Multimodal Models

**Authors:** Zhengzheng Tang, Hao Zhu, Zhewei Chen, Tao Dajiang
**Published:** 2026-12-04
**arXiv:** [2612.06681v1](https://arxiv.org/abs/2612.06681v1)
**Categories:** cs.CV, cs.AI
**Utility Score:** 0.87

## Abstract

Modern vision-language models rely on dense Transformer visual towers whose execution cost dominates multimodal perception on resource-constrained hardware, yet replacing them is difficult because the frozen language receiver expects a specific ordered-token interface. We study whether a native spiking recurrent architecture can serve as such a replacement under a controlled boundary in which the receiver, token interface, answer head, and decoding procedure remain fixed and the replacement is constrained to a matched deployed parameter count. We introduce NeuronSpark-Vision, which combines independent multi-directional selective membrane recurrence, a content-dependent recurrent-frame readout, and a parameter-semantic fitting strategy, together with a path-specific hardware mapping that isolates the exact subset of event operations admitting precomputed add-only execution. Across five i

## Key Contributions

- NeuronSpark-Vision: parameter-matched spiking recurrent towers replace frozen dense ViT visual towers behind a fixed token interface for multimodal models
- Published 2026-12-04

## Activation

neuronspark, vision, parameter, matched, spiking, visual, tow, utility-0.87
