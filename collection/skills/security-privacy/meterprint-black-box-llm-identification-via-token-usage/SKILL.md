---
name: meterprint-black-box-llm-identification-via-token-usage
description: "MeterPrint: Black-Box LLM Identification via Token-Usage Side Channels"
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.06667v1
utility: 0.87
published: 2026-12-04
---

# MeterPrint: Black-Box LLM Identification via Token-Usage Side Channels

**Authors:** Jiankai Jin, Xiangzheng Zhang, Zhao Liu, Wenzhuo Xu...
**Published:** 2026-12-04
**arXiv:** [2612.06667v1](https://arxiv.org/abs/2612.06667v1)
**Categories:** cs.AI
**Utility Score:** 0.87

## Abstract

Commercial LLM access increasingly passes through resellers and routing layers, and a client typically cannot be certain which LLM version serves an endpoint: it may serve the advertised version or silently substitute a cheaper one. We formalize this problem as black-box LLM-version identification: given only ordinary API access, identify the exact LLM version behind an endpoint. We present MeterPrint to address it. Unlike approaches that read stochastic response text, MeterPrint anchors identity in prompt-side token counts, a signal that is stable under repeated queries and tied to the supplier's own billing. A language fingerprint is computed from the prompt-side token counts returned for a fixed English paragraph and its Chinese translation. It narrows the endpoint to a small candidate set of LLM versions, typically within one LLM family. Five auxiliary evidence sources (e.g., reasoni

## Key Contributions

- MeterPrint: prompt-side token counts form a stable side-channel fingerprint identifying the exact LLM version behind an API endpoint - reseller substitution detectable
- Published 2026-12-04

## Activation

meterprint, black, box, llm, identification, via, token, usage, utility-0.87
