---
name: separating-rate-from-signal-in-per-token-masking
description: "Separating Rate from Signal in Per-Token Masking Schedules in Diffusion Language Models"
tags: [cs.CL, cs.AI]
source: arxiv
arxiv_id: 2612.07723v1
utility: 0.85
published: 2026-12-04
---

# Separating Rate from Signal in Per-Token Masking Schedules in Diffusion Language Models

**Authors:** Övgü Özdemir, Erdem Akagündüz
**Published:** 2026-12-04
**arXiv:** [2612.07723v1](https://arxiv.org/abs/2612.07723v1)
**Categories:** cs.CL, cs.AI
**Utility Score:** 0.85

## Abstract

Masked diffusion language models corrupt text by replacing tokens with a mask symbol, and in the standard formulation every token is masked with the same probability. Several methods make that probability depend on a per-token weight derived from a signal such as corpus frequency. Such a schedule can change three things at once: the masking rate, the spread of the weights across tokens, and which token receives which weight. Only the last carries token-level information, and reported gains have not been separated among the three. We give a protocol of three matched controls that separates them. Two practices accompany it: fixing the mean weight by construction, and a check, run before training, that the weights order tokens as intended. Using an $80$M-parameter model on WikiText-103, we apply the protocol to BERT similarity, which measures how typical a token is of its context. The BERT-

## Key Contributions

- Matched controls separate masking rate, weight spread and token-signal effects in diffusion LM masking schedules - only the last carries token-level information
- Published 2026-12-04

## Activation

separating, rate, from, signal, in, per, token, masking, utility-0.85
