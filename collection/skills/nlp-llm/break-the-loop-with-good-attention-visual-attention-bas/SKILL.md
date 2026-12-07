---
name: break-the-loop-with-good-attention-visual-attention-bas
description: "Break the Loop with Good Attention: Visual-Attention-Based Probes in GRPO Rewards to Mitigate Repetition Collapse"
tags: [cs.CL, cs.CV, cs.LG]
source: arxiv
arxiv_id: 2612.06666v1
utility: 0.86
published: 2026-12-04
---

# Break the Loop with Good Attention: Visual-Attention-Based Probes in GRPO Rewards to Mitigate Repetition Collapse

**Authors:** Isabella Shapland, Hardy Chen, Cihang Xie, Yuyin Zhou
**Published:** 2026-12-04
**arXiv:** [2612.06666v1](https://arxiv.org/abs/2612.06666v1)
**Categories:** cs.CL, cs.CV, cs.LG
**Utility Score:** 0.86

## Abstract

Reasoning vision-language models trained with GRPO can fail on hard or out-of-distribution inputs by repeating until they exhaust the generation budget instead of answering. We find this collapse coincides with attention drifting from the image to generated text, and that layer-head attention predicts response correctness. Because this signal is imperfect, direct reward shaping can favor confident misreads. We introduce FT-GRPO, which uses a frozen attention probe only within task-reward ties through an order-preserving advantage perturbation. Non-tied rollouts remain vanilla-equivalent, and the probe requires no new grounding annotations. On Qwen3-VL-8B-Thinking, FT-GRPO improves in-domain accuracy by $3.4$ points and the seven-benchmark OOD mean by $2.4$ points, while reducing $4$-gram repetition and truncation by roughly one third. A length control costs $20.9$ in-domain points, and r

## Key Contributions

- FT-GRPO: frozen visual-attention probes break GRPO repetition collapse - image-to-text attention drift predicts correctness, used only in task-reward ties
- Published 2026-12-04

## Activation

break, the, loop, with, good, attention, visual, attention, bas, utility-0.86
