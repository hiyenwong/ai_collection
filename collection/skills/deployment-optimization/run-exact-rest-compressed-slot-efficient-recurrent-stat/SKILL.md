---
name: run-exact-rest-compressed-slot-efficient-recurrent-stat
description: "Run Exact, Rest Compressed: Slot-Efficient Recurrent State Caching for Hybrid LLM Serving"
tags: [cs.LG, cs.CL, cs.DC]
source: arxiv
arxiv_id: 2612.07603v1
utility: 0.87
published: 2026-12-04
---

# Run Exact, Rest Compressed: Slot-Efficient Recurrent State Caching for Hybrid LLM Serving

**Authors:** Runguo Li, Dezhen Lu, Lingxiang Gao
**Published:** 2026-12-04
**arXiv:** [2612.07603v1](https://arxiv.org/abs/2612.07603v1)
**Categories:** cs.LG, cs.CL, cs.DC
**Utility Score:** 0.87

## Abstract

Hybrid language models replace most attention layers with linear-attention or state-space layers that carry a fixed-size recurrent state. In serving, this state is the scarce resource: prefix caching needs copies of it, and engines either reserve several full-precision state slots per request, which caps concurrency while memory sits idle, or compress the running state, which costs up to 11 points of reasoning accuracy. We show that this dilemma comes from giving one precision to two different uses of the state. A running state is rewritten at every token, so its rounding errors accumulate in proportion to a head's memory length; a resting state, held as a snapshot or a cached prefix, is rounded once, and we prove that the recurrence contracts this error and bounds it per output channel when the state is quantized along its value axis. StateTier therefore runs exact and rests compressed:

## Key Contributions

- Hybrid LLM serving: run state exact (per-token rounding compounds), idle states compressed - resolves the concurrency-vs-accuracy dilemma of recurrent state slots
- Published 2026-12-04

## Activation

run, exact, rest, compressed, slot, efficient, recurrent, stat, utility-0.87
