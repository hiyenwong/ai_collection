---
name: procap-decomposing-credit-assignment-for-long-horizon
description: "ProCAP: Decomposing Credit Assignment for Long-Hor..."
tags: [cs.AI, cs.CL]
source: arxiv
arxiv_id: 2611.37624v1
utility: 0.9
published: 2026-11-27
---

# ProCAP: Decomposing Credit Assignment for Long-Horizon Agentic Reinforcement Learning

**Authors:** Weihong Zhong, Xuan Luo, Mao Zheng, Mingyang Song, Xiaocheng Feng...
**Published:** 2026-11-27
**arXiv:** [2611.37624v1](https://arxiv.org/abs/2611.37624v1)
**Categories:** cs.AI, cs.CL
**Utility Score:** 0.9

## Abstract

Long-horizon language-model agents must coordinate dozens of local decisions toward a single delayed outcome. While the recent de facto method, Group Relative Policy Optimization (GRPO), avoids a learned critic, it broadcasts one episode-level advantage uniformly across every turn, obscuring which actions helped or harmed the trajectory. Existing turn-level process rewards offer finer supervision, yet reducing each turn to a single score or label blurs a fundamental distinction: an action can advance a subgoal while simultaneously violating core task requirements. To resolve this tension, we introduce ProCAP, a process reward framework that decomposes turn-level credit assignment into multidimensional behavioral assessment and principled, rule-based attribution. Drawing on multidimensional models of human work performance, ProCAP evaluates Compliance with task constraints, Adaptation to available information, and Progress beyond the current state as separate, non-exclusive dimensions. To operationalize these dimensions, ProCAP pairs a frozen LLM judge that assigns categorical turn-level labels from the task and preceding interaction with programmatic checks for execution errors and repeated failures. An explicit attribution layer aggregates these signals into bounded turn credits, directly capping credit whenever Compliance or execution fails, and combines them with GRPO's outcome advantages. Across AppWorld, ClawGym, and PinchBench at 4B and 9B scales, ProCAP yields consiste

## Key Contributions

- Novel research in cs.AI, cs.CL
- Published 2026-11-27

## Activation

procap, decomposing, credit, assignment, longhorizon, agentic, reinforcement, learning
