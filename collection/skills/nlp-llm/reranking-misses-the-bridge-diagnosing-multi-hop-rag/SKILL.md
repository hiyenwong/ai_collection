---
name: reranking-misses-the-bridge-diagnosing-multi-hop-rag
description: "Reranking Misses the Bridge: Diagnosing Multi-Hop RAG Failures with Grounded-Bridge Reranking"
tags: [cs.CL, cs.AI, cs.IR]
source: arxiv
arxiv_id: 2612.06892v1
utility: 0.87
published: 2026-12-04
---

# Reranking Misses the Bridge: Diagnosing Multi-Hop RAG Failures with Grounded-Bridge Reranking

**Authors:** Jeewoo Yoon, Seong Choi, Jinyoung Han
**Published:** 2026-12-04
**arXiv:** [2612.06892v1](https://arxiv.org/abs/2612.06892v1)
**Categories:** cs.CL, cs.AI, cs.IR
**Utility Score:** 0.87

## Abstract

Retrieval-augmented generation (RAG) has become the standard recipe for knowledge-intensive question answering, and its hardest setting is multi-hop QA, where evidence must be chained across passages. However, the reranker that selects which retrieved passages reach the reader often fails in this setting: standard cross-encoders and listwise LLM rerankers are unstable or even harmful on multi-hop queries. We trace this failure to the query-invisible bridge: a later-hop gold passage is relevant to an intermediate bridge entity rather than to the query surface, so relevance-based rerankers demote or drop gold that is already in the candidate pool; we confirm this diagnosis causally with an oracle bridge-injection probe. To address this issue, we propose Grounded-Bridge Reranking (GBR), a training-free reranker that (i) recovers the bridge entity through a citation-backed reasoning chain in

## Key Contributions

- Multi-hop RAG rerankers fail on query-invisible bridge passages (relevant to intermediate entities, not the query); grounded-bridge reranking fixes the demotion
- Published 2026-12-04

## Activation

reranking, misses, the, bridge, diagnosing, multi, hop, rag, utility-0.87
