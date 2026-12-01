---
name: masa-multi-agent-asynchronous-structural-adaptation-for
description: "MASA: Multi-Agent Asynchronous Structural Adaptati..."
tags: [cs.CL, cs.MA]
source: arxiv
arxiv_id: 2611.40631v1
utility: 0.9
published: 2026-11-30
---

# MASA: Multi-Agent Asynchronous Structural Adaptation for Efficient Heterogeneous Agent Systems

**Authors:** Fulin Lin, Yuqing Huang, Zhaofen Wu, Ling Liu, Hongwei Wang
**Published:** 2026-11-30
**arXiv:** [2611.40631v1](https://arxiv.org/abs/2611.40631v1)
**Categories:** cs.CL, cs.MA
**Utility Score:** 0.9

## Abstract

While Multi-Agent Systems (MAS) exhibit superior reasoning capabilities, their deployment is hindered by prohibitive inference latency and token costs. Existing optimization methods typically decouple topology generation from model routing and rely on a static "generate-then-optimize" paradigm, failing to address the dynamic trade-off between task structure and model heterogeneity. To address this, we propose MASA (Multi-agent Asynchronous Structural Adaptation), a training-free framework that performs online joint optimization of agent topology and backbone routing via a Stream-MCTS algorithm. MASA iteratively refines the task stream using graph rewriting operators, while employing an asynchronous pipelining mechanism to effectively mask the search overhead. This process is guided by a Max-Backup strategy, which balances throughput against agility to accurately navigate the combinatorial search space of heterogeneous agents. Empirical results on complex reasoning benchmarks demonstrate that MASA achieves a superior Pareto frontier, significantly reducing end-to-end latency compared to static and decoupled baselines.

## Key Contributions

- Novel research in cs.CL, cs.MA
- Published 2026-11-30

## Activation

masa, multiagent, asynchronous, structural, adaptation, efficient, heterogeneous, agent, systems
