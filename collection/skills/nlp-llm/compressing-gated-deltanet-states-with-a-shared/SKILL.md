---
name: compressing-gated-deltanet-states-with-a-shared
description: "Compressing Gated DeltaNet States with a Shared Value Basis and an Adaptive Resi"
tags: [arxiv, nlp-llm]
source: arxiv
arxiv_id: 2612.02307
utility: 0.86
published: 2026-12-02
---

# Compressing Gated DeltaNet States with a Shared Value Basis and an Adaptive Residual

**Authors:** Ivan Krivorotov, Egor Maximov, Aleksei Merkelov, Vasiliy Alekseev, Valentin Beliaev, Nikita Arsenin, Dmitry Bocharov, Aleksei Goncharov
**Published:** 2026-12-02
**arXiv:** [2612.02307](https://arxiv.org/abs/2612.02307)
**Utility Score:** 0.86
**Category:** nlp-llm

## Abstract

Gated DeltaNet maintains a recurrent state matrix for every active request. With the model weights fixed, we calibrate a value basis shared across layers and requests and pair it with a low-rank residual that adapts during generation. Each write introduces at most one new direction. The model reads from the updated factors before reducing the residual by spectral truncation (Spectral) or a single plane rotation (Plane). On Qwen3.5-2B, sharing uses 11.4% less persistent recurrent storage at batch eight than a fully adaptive factorization matched for FP32 storage at batch one. The fully adaptive control scores slightly higher on RULER and similarly on LongBench. Packing the coefficients in INT8 gives $9.17\times$ compression relative to dense FP32 states at batch eight, including bases and scales. With 4K prompt budgets, Spectral and Plane score 0.09 and 0.26 points below dense on RULER, respectively, and both are within 0.11 points on LongBench. On Qwen3.5-4B at batch one, Plane compresses the recurrent states by $7.21\times$ and scores 0.04 points below dense on RULER and 0.12 below on LongBench. At batch 64 on Qwen3.5-2B, INT8 Plane reaches $9.

## Key Points

- Compresses Gated DeltaNet recurrent states via shared value basis + adaptive low-rank residual

## Activation

compressing, gated, deltanet, states, with, a, shared, 2612.02307
