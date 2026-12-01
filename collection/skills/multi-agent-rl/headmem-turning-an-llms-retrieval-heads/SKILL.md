---
name: headmem-turning-an-llms-retrieval-heads
description: "HeadMem: Turning an LLM's Retrieval Heads into a C..."
tags: [cs.AI]
source: arxiv
arxiv_id: 2611.41395v1
utility: 0.96
published: 2026-11-30
---

# HeadMem: Turning an LLM's Retrieval Heads into a Compact Memory for Later Question

**Authors:** Qingsen Ma, Dianyun Wang, Jiahong Liu, Yaoye Wang, Irwin King
**Published:** 2026-11-30
**arXiv:** [2611.41395v1](https://arxiv.org/abs/2611.41395v1)
**Categories:** cs.AI
**Utility Score:** 0.96

## Abstract

Documents, codebases and agent histories are read long before their questions arrive and are then queried many times. Their memory may serve any later question. Compressing the KV cache before the questions keeps this memory small but loses the evidence. Storing the full cache keeps the evidence but costs gigabytes per document, and dense retrievers bring an embedding model and an index of their own. We show that the LLM already contains a retriever that keeps the memory small and still finds the evidence. Its retrieval heads, detected once per model, find the evidence even when they read the question alone. They are token-matching heads, and masking them hurts the model's own long-context reading far more than masking random heads. \ours{} stores only the compressed keys of these heads, using $290\times$ less memory than the KV cache of Llama-3.1-8B. For each question, the heads' own softmax selects the tokens the model re-reads. It needs no training, no model besides the LLM and no pass over the context per question. On multi-question RULER-style contexts, \ours{} alone beats four KV compression methods by a wide margin. Because it only proposes tokens to re-read, it combines readily with the memories already in use. On Llama-3.1-8B it can share the token budget of a KV cache compressed by StreamingLLM or SnapKV and keep over 90\% of its full-budget score at every length. Fused with BM25 or a dense retriever, it beats BM25 and reranked dense RAG at 128k tokens on both this 

## Key Contributions

- Novel research in cs.AI
- Published 2026-11-30

## Activation

headmem, turning, llms, retrieval, heads, into, compact, memory, later, question
