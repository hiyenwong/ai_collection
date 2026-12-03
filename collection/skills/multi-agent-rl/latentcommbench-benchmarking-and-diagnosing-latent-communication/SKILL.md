---
name: latentcommbench-benchmarking-and-diagnosing-latent-communication
description: "LatentCommBench: Benchmarking and Diagnosing Laten..."
tags: [cs.LG]
source: arxiv
arxiv_id: 2612.03355v1
utility: 1.0
published: 2026-12-02
---

# LatentCommBench: Benchmarking and Diagnosing Latent Communication in Multi-Agent LLM Systems

**Authors:** Yicheng Tao, Yitian Wang, Haotian Liu, Hongteng Xu
**Published:** 2026-12-02
**arXiv:** [2612.03355v1](https://arxiv.org/abs/2612.03355v1)
**Categories:** cs.LG
**Utility Score:** 1.0

## Abstract

While latent communication allows agents built on large language models to exchange hidden states or key-value caches instead of decoded text, its advantage over single-model inference and text communication remains unclear. Although existing studies report accuracy gains and speedups, these gains are difficult to interpret, primarily because the evaluations lack consistent reference baselines, unified cost accounting, and causal attribution of message content. In this study, we introduce \textbf{LatentCommBench}, an evaluation benchmark with targeted mechanism analyses that compares seven representative training-free and learned latent communication methods. Experiments are conducted in two distinct settings: \textbf{shared-input collaboration} and \textbf{private-evidence transfer}. Specifically, we report task performance together with end-to-end latency and communication payload, thereby placing accuracy and efficiency under a unified accounting. Under these controlled comparisons, no latent method surpasses the single-model or text-based baselines in average score in either setting, and the top-performing learned interface trails text communication between the same agents by 11.81 points while transmitting approximately 12,700 times its payload. Furthermore, targeted mechanism analyses identify four factors that partially explain these shortfalls, i.e., receivers that largely ignore sample-specific message content, contextual contamination from transferred caches, numeri

## Key Contributions

- Novel research in cs.LG
- Published 2026-12-02

## Activation

latentcommbench, benchmarking, diagnosing, latent, communication, multiagent, systems
