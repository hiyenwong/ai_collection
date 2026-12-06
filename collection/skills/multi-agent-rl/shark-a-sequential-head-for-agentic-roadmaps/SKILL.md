---
name: shark-a-sequential-head-for-agentic-roadmaps
description: "SHARK: A Sequential Head for Agentic Roadmaps over Evolving ToolKits"
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.05225
utility: 0.86
published: 2026-12-03
---

# SHARK: A Sequential Head for Agentic Roadmaps over Evolving ToolKits

**Authors:** Shuquan Man, Huiping Zhuang
**Published:** 2026-12-03
**arXiv:** [2612.05225](https://arxiv.org/abs/2612.05225)
**Categories:** cs.AI
**Utility Score:** 0.86

## Abstract

Function-calling large language model (LLM) agents must plan dependencies across tools and adapt each call to intermediate observations. Existing planners are usually trained separately from the executor. Their plans can be structurally valid yet difficult for the target model to execute. Toolkits also evolve after deployment, but planner updates often require retraining, replay, or growing textual memory. We introduce SHARK, an executor-grounded planner that shares the target model's frozen backbone. During training, SHARK retains teacher-proposed routes with positive target-executor outcomes and fits them with a compact sequential head. During inference, the head provides a non-binding roadmap before execution. The native LM head still generates arguments and revises actions from tool observations. This shared-backbone design removes the need for a separate planner LM. Recursive suffic

## Key Contributions

- SHARK: executor-grounded planner shares the target model's frozen backbone and retains teacher routes by executor outcomes, adapting to evolving toolkits without retraining
- Published 2026-12-03

## Activation

shark, a, sequential, head, for, agentic, roadmaps, utility-0.86
