---
name: d-acr-dialogue-aware-context-retrieval-for-long-term
description: "D-ACR: Dialogue-Aware Context Retrieval for Long-Term Conversational Memory"
tags: [arxiv, multi-agent-rl]
source: arxiv
arxiv_id: 2612.01976
utility: 1.0
published: 2026-12-02
---

# D-ACR: Dialogue-Aware Context Retrieval for Long-Term Conversational Memory

**Authors:** Nayoung Choi, Jonathan Zhang, Jinho D. Choi
**Published:** 2026-12-02
**arXiv:** [2612.01976](https://arxiv.org/abs/2612.01976)
**Utility Score:** 1.0
**Category:** multi-agent-rl

## Abstract

AI assistants now accumulate conversation history spanning days, months, or years, making retrieval of past context essential for grounded responses. Users may seek specific details from prior interactions, either explicitly through history search or implicitly during ongoing conversations. Unlike typical document retrieval in RAG settings, dialogue history forms a coherent sequential discourse in which the meaning of an utterance depends on its surrounding context. Existing approaches construct dialogue retrieval units through segmentation, summarization, or hybrid memory construction, but these units are constructed offline and therefore cannot adapt to the information needs expressed by the current query. We propose D-ACR (Dialogue-Aware Context Retrieval), which dynamically identifies relevant segments at query time via KadaneDial, our adaptation of Kadane's maximum-subarray algorithm to the dialogue domain. Across four conversational memory benchmarks and four backbone LLMs, D-ACR achieves the highest retrieval hit and recall while retrieving fewer turns than other strong methods, and maintains stable performance regardless of the backbone LLM.

## Key Points

- Dialogue-aware context retrieval: retrieval that respects discourse position of utterances in long-term conversation memory

## Activation

d, acr, dialogue, aware, context, retrieval, for, long, term, 2612.01976
