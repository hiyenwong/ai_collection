---
name: doubtmem-operation-level-faithfulness-rewards-for-hallu
description: "DoubtMem: Operation-Level Faithfulness Rewards for Hallucination-Resistant Memory Extraction"
tags: [cs.CL, cs.AI]
source: arxiv
arxiv_id: 2612.06943v1
utility: 0.87
published: 2026-12-04
---

# DoubtMem: Operation-Level Faithfulness Rewards for Hallucination-Resistant Memory Extraction

**Authors:** Zepeng Bao, Tao Ruan, Sheng Yan, Luowen Liu...
**Published:** 2026-12-04
**arXiv:** [2612.06943v1](https://arxiv.org/abs/2612.06943v1)
**Categories:** cs.CL, cs.AI
**Utility Score:** 0.87

## Abstract

Large language model (LLM) agents that serve the same user across sessions rely on persistent memory, built through a pipeline in which extraction writes memory entries, update revises them, and question answering retrieves them to respond. This pipeline is vulnerable to memory hallucination at the extraction stage, where an agent may fabricate an unstated fact or mistake an assistant suggestion for a user preference. The unsupported entry enters the bank, propagates through later updates and retrieval, and corrupts downstream answers. Current RL-based memory agents are trained only with outcome rewards such as final QA accuracy, so a hallucinated memory that happens to support a correct answer is rewarded the same as a faithful one, leaving extraction-stage hallucination unsupervised. We close this gap by formulating reliable memory formation as operation-level faithfulness optimization

## Key Contributions

- DoubtMem: operation-level faithfulness rewards catch memory hallucination at extraction time, stopping unsupported entries propagating through update and retrieval
- Published 2026-12-04

## Activation

doubtmem, operation, level, faithfulness, rewards, for, hallu, utility-0.87
