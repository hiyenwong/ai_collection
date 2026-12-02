---
name: anchor-amortized-kv-cache-compaction-for-procedural
description: "Anchor: Amortized KV-Cache Compaction for Procedural Skills"
tags: [arxiv, multi-agent-rl]
source: arxiv
arxiv_id: 2612.02283
utility: 1.0
published: 2026-12-02
---

# Anchor: Amortized KV-Cache Compaction for Procedural Skills

**Authors:** Weixing Wang, Kexin Wang, Benjamin Bergner, Shayan Jawed, Yinghan Zhao, Bei Chen, Jens Lehmann, Cheng Wang
**Published:** 2026-12-02
**arXiv:** [2612.02283](https://arxiv.org/abs/2612.02283)
**Utility Score:** 1.0
**Category:** multi-agent-rl

## Abstract

LLM agents increasingly rely on long procedural skills: prompts packaging tool schemas and invocation instructions that consume extensive context on every request. KV-cache compaction promises to reclaim this budget by emitting a compacted KV prefix for unseen skills in a single forward pass, yet existing methods perform poorly on procedural skills, producing missing or inaccurate tool calls. We identify a key training mechanism behind this, the anchoring effect: when knowledge-preservation (reconstruction) and instruction-following (tool-calling) objectives are trained sequentially, the second stage erases most of what the first stage stored, leading to suboptimal final tool-call accuracy. We therefore present ANCHOR (Amortized Neural KV Compaction with Held-On Reconstruction), an emitter network trained with on-policy distillation anchored by a low-weight reconstruction objective that keeps stored knowledge intact while improving tool-call fidelity.

## Key Points

- Anchor: amortized KV-cache compaction specialized for procedural skill prompts (tool schemas) consumed on every request

## Activation

anchor, amortized, kv, cache, compaction, for, procedural, 2612.02283
