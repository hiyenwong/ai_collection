---
name: vibes-learning-budgeted-multimodal-evidence-selection-f
description: "ViBES: Learning Budgeted Multimodal Evidence Selection for Agentic Reasoning"
tags: [cs.MA, cs.AI, cs.CV]
source: arxiv
arxiv_id: 2611.39967
utility: 0.85
published: 2026-11-29
---

# ViBES: Learning Budgeted Multimodal Evidence Selection for Agentic Reasoning

**Authors:** 
**Published:** 2026-11-29
**arXiv:** [2611.39967](https://arxiv.org/abs/2611.39967)
**Categories:** cs.MA, cs.AI, cs.CV
**Utility Score:** 0.85

## Abstract

Recent advances in agentic retrieval-augmented generation (RAG) enable models to iteratively search and reason over external evidence, while multimodal agents further extend these capabilities through visual inspection. However, selecting relevant image-text records and fine-grained visual evidence under limited tool budgets remains challenging, and how these decisions affect the predictability of answer correctness is not well understood. We introduce ViBES, an open-weight multimodal agent for evidence-grounded reasoning over indexed image-text collections that integrates iterative retrieval, record inspection, and targeted visual cropping. We train the agent through supervised fine-tuning and reinforcement learning using a reward that combines answer correctness with recall of annotated supporting records. We further develop ViBES-Lens, a reasoning-conditioned visual region selector that combines the agent's reasoning state with image-patch features to identify informative regions without bounding-box annotations. We evaluate ViBES on two general-purpose benchmarks, MC-Search and WebQA, and SAGE, a specialized plant-disease benchmark that allows us to examine the value of fine-tuning smaller models for domain-specific reasoning. At the 8B scale, ViBES improves average answer accuracy by 13.6 percentage points and gold-evidence recall by 20.2 points over matched one-shot RAG, with gains largely retained across two external agent harnesses without retraining. Notably, on SAGE

## Key Contributions

- ViBES: open-weight multimodal agent learns budgeted image-text evidence selection with record inspection and targeted visual cropping for agentic RAG
- Published 2026-11-29

## Activation

vibes, learning, budgeted, multimodal, evidence, selection, f, utility-0.85
