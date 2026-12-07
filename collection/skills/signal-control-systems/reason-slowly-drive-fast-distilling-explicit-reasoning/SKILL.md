---
name: reason-slowly-drive-fast-distilling-explicit-reasoning
description: "Reason Slowly, Drive Fast: Distilling Explicit Reasoning into Latent Tokens for End-to-End Driving"
tags: [cs.CV, cs.AI, cs.CL, cs.LG]
source: arxiv
arxiv_id: 2612.07060v1
utility: 0.86
published: 2026-12-04
---

# Reason Slowly, Drive Fast: Distilling Explicit Reasoning into Latent Tokens for End-to-End Driving

**Authors:** Yifeng Xiong, Chenxi Lin, Feng Qiao, Wei Liu...
**Published:** 2026-12-04
**arXiv:** [2612.07060v1](https://arxiv.org/abs/2612.07060v1)
**Categories:** cs.CV, cs.AI, cs.CL, cs.LG
**Utility Score:** 0.86

## Abstract

Reasoning can improve end-to-end driving in rare and ambiguous scenarios, but placing explicit reasoning on the inference path introduces sequential computation that is undesirable for latency-sensitive deployment. We present RIDE (Reasoning Internalization through Distillation for Efficient Driving), a framework that internalizes explicit reasoning into latent decision tokens, preserving its benefits for planning without generating reasoning traces at inference. RIDE employs two structurally identical VLM paths that differ in their access to reasoning. The slow path processes driving context together with verified reasoning text, compressing this information into latent decision tokens that serve as the semantic interface to the lightweight downstream modules. We then freeze the slow path and initialize the fast path from its weights. Through self-distillation, the fast path learns to m

## Key Contributions

- RIDE internalizes explicit driving reasoning into latent decision tokens - slow-path reasoning distillation without inference-time trace generation
- Published 2026-12-04

## Activation

reason, slowly, drive, fast, distilling, explicit, reasoning, utility-0.86
