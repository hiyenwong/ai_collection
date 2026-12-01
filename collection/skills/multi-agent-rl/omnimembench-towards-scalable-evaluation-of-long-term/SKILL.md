---
name: omnimembench-towards-scalable-evaluation-of-long-term
description: "OmniMemBench: Towards Scalable Evaluation of Long-..."
tags: [cs.AI]
source: arxiv
arxiv_id: 2611.41580v1
utility: 0.9
published: 2026-11-30
---

# OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory

**Authors:** Junhan Shi, Qiyi Wang, Zhenning Shi, Xiongwei Wu, Ming Ma...
**Published:** 2026-11-30
**arXiv:** [2611.41580v1](https://arxiv.org/abs/2611.41580v1)
**Categories:** cs.AI
**Utility Score:** 0.9

## Abstract

Multimodal agents that interact with users over days or months must remember not only what was said, but also what was shown, heard, and played. Current memory benchmarks offer limited modality coverage and often rely on aggregate scores that conflate retrieval and answer-generation errors. We introduce OmniMemBench, a long-term memory benchmark of multi-session dialogues that interleave images, audio, and video, with 103 characters and 6,655 QAs across eight task types and four context tiers. An anti-leakage pipeline filters out questions that a text-only model can answer from the dialogue alone. Two LLM-judged retrieval metrics, Clue Coverage and Entry Relevance, score the retrieved content rather than entry IDs, so RAG and memory systems can be diagnosed on the same scale. Injecting unrelated distractor sessions scales the context from 128K to 1M tokens while keeping the evidence and answers fixed. We evaluate 13 pipeline configurations and seven full-context models with GLM-5.2 as the judge, and validate its answer and retrieval scores against independent human annotations. The strongest full-context models score highest overall, while simple retrieval remains better at single-hop fact lookup. Converting media to captions works better than indexing raw media in all four methods that support both, yet case studies show that captions can drop perceptual details, raw-media retrieval can miss the required entry, and the QA model can misread correctly retrieved media. Retrievi

## Key Contributions

- Novel research in cs.AI
- Published 2026-11-30

## Activation

omnimembench, towards, scalable, evaluation, longterm, omnimodal, agent, memory
