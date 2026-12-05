---
name: s2mem-from-sparse-cues-to-decision-relevant-memory
description: "S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models"
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.06133
utility: 0.86
published: 2026-12-03
---

# S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models

**Authors:** 
**Published:** 2026-12-03
**arXiv:** [2612.06133](https://arxiv.org/abs/2612.06133)
**Categories:** cs.AI
**Utility Score:** 0.86

## Abstract

Memory-augmented Vision-Language-Action (VLA) models hold strong promise for long-horizon robotic manipulation, yet their effectiveness remains limited by dual sparsity: (1) decisive visual cues are fleeting during execution, and (2) most demonstrated actions are predictable from the current view alone, causing standard action fine-tuning to erode historical readout and action reliance. To tackle this dual-sparsity challenge, we propose S$^2$Mem, a memory framework that enables VLA policies to retain, interpret, and actively act upon past visual evidence. Specifically, S$^2$Mem addresses this challenge through three key designs: (1) Multi-Scale Event Memory, which combines a recent visual window, discrete cosine transform (DCT)-encoded proprioceptive history, and a dynamic keyframe bank to retain critical frames at eviction using visual cues and retrospective motion; (2) Representation-Preserving Adaptation, which constrains Vision-Language Model (VLM) updates via Low-Rank Adaptation (LoRA) while fully adapting the action expert to preserve historical readout without auxiliary visual question answering (VQA) or subtask text supervision; and (3) Masked Past-Event Reconstruction, which trains memory queries to recover frozen DINOv2 features of masked historical events to compensate for sparse action supervision. Among the compared methods, S$^2$Mem achieves state-of-the-art performance, with success rates of 96.3% on RoboTwin-MeM, where it outperforms EventVLA by 21.1 percentag

## Key Contributions

- S2Mem: multi-scale event memory + decision-relevant readout for VLA manipulation policies under dual sparsity of fleeting visual cues and predictable actions
- Published 2026-12-03

## Activation

s2mem, from, sparse, cues, to, decision, relevant, memory, utility-0.86
