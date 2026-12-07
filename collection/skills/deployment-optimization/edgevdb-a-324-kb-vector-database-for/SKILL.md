---
name: edgevdb-a-324-kb-vector-database-for
description: "EdgeVDB: A 324 KB Vector Database for Sub-Millisecond On-Device RAG"
tags: [cs.DB, cs.AI, cs.IR]
source: arxiv
arxiv_id: 2612.07423v1
utility: 0.86
published: 2026-12-04
---

# EdgeVDB: A 324 KB Vector Database for Sub-Millisecond On-Device RAG

**Authors:** Jigyansha Jeevan Rout, Amlan Anurag
**Published:** 2026-12-04
**arXiv:** [2612.07423v1](https://arxiv.org/abs/2612.07423v1)
**Categories:** cs.DB, cs.AI, cs.IR
**Utility Score:** 0.86

## Abstract

Retrieval-augmented generation is moving onto phones and other edge devices, where the retrieval layer must fit in a small binary, run without a server, and perform well on mobile processors. We present EdgeVDB, an open-source embedded vector database written in C++17 with a single C interface used by Kotlin, Swift and Python bindings. Around an HNSW index it packages lexical (BM25) and structural ranking signals, a rule-based entity graph, an object and relation store, and device-to-device replication, in a 324 KB library. We evaluate the index on real sentence embeddings on four Android devices with processors from two vendors: a flagship (Snapdragon 8 Gen 3) and three mid-range chips. On all four, EdgeVDB is the fastest engine we tested at high recall. Over 57,638 vectors it reaches 0.994 recall@10 at a median of 0.48 ms per query on the flagship and 0.61 to 0.72 ms on the mid-range d

## Key Contributions

- EdgeVDB: 324 KB embedded vector DB with HNSW + BM25 + entity graph + device-to-device replication for sub-millisecond on-device RAG
- Published 2026-12-04

## Activation

edgevdb, a, 324, kb, vector, database, for, utility-0.86
