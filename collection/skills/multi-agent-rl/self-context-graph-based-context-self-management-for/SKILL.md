---
name: self-context-graph-based-context-self-management-for
description: "Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents"
tags: [arxiv, multi-agent-rl]
source: arxiv
arxiv_id: 2612.01681
utility: 1.0
published: 2026-12-02
---

# Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents

**Authors:** Ziheng Wang, Chengyi Yang, Renxu Bao, Zhishang Xiang, Chengsong Huang, Wenhao Li, Junnan Zhu, Delai Qiu, Yining Wang, Shengping Liu, Jinsong Su
**Published:** 2026-12-02
**arXiv:** [2612.01681](https://arxiv.org/abs/2612.01681)
**Utility Score:** 1.0
**Category:** multi-agent-rl

## Abstract

Effective context management is essential for long-horizon agents because context is a finite resource, and context windows of any size remain subject to context pollution and information relevance concerns. However, existing approaches assume that keeping critical findings in the interaction history is sufficient for later decisions and struggle with accumulating context noise and irreversible context compaction. To address these challenges, we propose Self-Context, a graph-based plug-and-play framework between the LLM and its native harness. It allows the LLM to take over context management through two components: graph management for structured exploration and history management for preserving critical interaction details. Graph management records exploration attempts and their findings in an editable working graph. History management uses fold and unfold to replace interaction history with summary notes and restore the original history when needed. Extensive experiments on three agent tasks show that Self-Context improves both task performance and interaction efficiency by keeping critical findings available for later decisions and maintaining exploration coherence.

## Key Points

- Graph-based context self-management: agents maintain/update a context graph instead of append-only history or lossy compaction

## Activation

self, context, graph, based, context, self, management, for, 2612.01681
