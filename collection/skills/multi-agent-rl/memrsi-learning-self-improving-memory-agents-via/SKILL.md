---
name: memrsi-learning-self-improving-memory-agents-via
description: "MemRSI: Learning Self-Improving Memory Agents via ..."
tags: [cs.CL, cs.AI, cs.LG]
source: arxiv
arxiv_id: 2611.36706v1
utility: 1.0
published: 2026-11-26
---

# MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution

**Authors:** Litong Liu, Tianxin Wei, Yuanchen Bei, Sikai Cheng, Xuying Ning...
**Published:** 2026-11-26
**arXiv:** [2611.36706v1](https://arxiv.org/abs/2611.36706v1)
**Categories:** cs.CL, cs.AI, cs.LG
**Utility Score:** 1.0

## Abstract

Effective memory management enables personalized agents to use historical interactions and adapt to evolving user needs, and recent advances in reinforcement learning (RL) have opened new opportunities for learning memory management policies. However, memory policy learning typically relies on a harness designed in advance. As the policy improves, its remaining failure modes and learning needs change, while a fixed harness continues to organize interaction, feedback, and optimization according to its original design, which can limit further improvement. To address this challenge, this paper introduces MemRSI, a framework for learning self-improving personal memory agents through recursive policy-harness evolution. MemRSI builds a multimodal Memory Environment with a structured Memory Bank, validated operations, source evidence, and outcome feedback; initializes the manager through Memory Policy Learning with SFT and State-Conditioned GRPO (SC-GRPO); and applies Recursive Policy-Harness Evolution, in which the manager diagnoses its own failures, revises the harness, and keeps a revision only when further learning improves memory utility. On three main multimodal long-term conversational memory benchmarks, MemRSI raises the average judge score by 8.6 points over the strongest controlled baseline. A policy trained only on Mem-Gallery also improves over its untrained manager in all seven unseen evaluation settings without adaptation, by up to 11.3 points. The benefits hold across

## Key Contributions

- Novel research in cs.CL, cs.AI
- Published 2026-11-26

## Activation

memrsi, learning, selfimproving, memory, agents, recursive, policyharness, evolution
