---
name: recall-or-recheck-evaluating-memory-augmented-agents
description: "Recall or Recheck? Evaluating Memory-Augmented Age..."
tags: [cs.AI]
source: arxiv
arxiv_id: 2611.37136v1
utility: 0.86
published: 2026-11-27
---

# Recall or Recheck? Evaluating Memory-Augmented Agents in Evolving Mobile Environments

**Authors:** Qiyi Wang, Weigao Sun, Junpeng Zhao, Keda Li, Junhan Shi...
**Published:** 2026-11-27
**arXiv:** [2611.37136v1](https://arxiv.org/abs/2611.37136v1)
**Categories:** cs.AI
**Utility Score:** 0.86

## Abstract

Long-term memory enables agents to retain past experience, yet existing evaluations largely treat accumulated memory as a self-contained source of truth. In an evolving mobile environment, however, historical records may disappear from the current application state while recent updates remain absent from memory. We introduce $R^2$-MobileMemory, an executable benchmark of 513 tasks across ten year-long bilingual mobile worlds that separates persistent memory formed earlier from the current application state, testing when agents should recall, recheck, or combine both sources. Across three agents and eight memory backends, persistent memory and device search are complementary, raising Qwen3.8-Max task success from 29.2\% without memory and 18.1\% without device search to 56.3\% when combined. Strong agents query memory on almost every task that needs earlier records, and most backends store over 90\% of those records, yet agents recover only about half of them even on the strongest backends. Task difficulty grows with the number of records a task requires rather than their age, and for strong agents most of this difficulty disappears once those records are provided. Simple dense retrieval performs on par with more costly LLM-based backends. Forming memory up to evaluation time helps tasks about the current state but hurts tasks that need earlier records, leaving overall success nearly unchanged. Together, these results show that memory-augmented agents depend not only on what m

## Key Contributions

- Novel research in cs.AI
- Published 2026-11-27

## Activation

recall, recheck, evaluating, memoryaugmented, agents, evolving, mobile, environments
