---
name: reasoning-on-demand-for-production-multi-agent-assistan
description: "Reasoning on Demand for Production Multi-Agent Assistants"
tags: [cs.AI, cs.CL, cs.MA]
source: arxiv
arxiv_id: 2612.06883v1
utility: 0.88
published: 2026-12-04
---

# Reasoning on Demand for Production Multi-Agent Assistants

**Authors:** Rohit Kumar, Eeshan Dhawan, Prateek Kulkarni
**Published:** 2026-12-04
**arXiv:** [2612.06883v1](https://arxiv.org/abs/2612.06883v1)
**Categories:** cs.AI, cs.CL, cs.MA
**Utility Score:** 0.88

## Abstract

A multi-agent assistant must repeatedly decide which agent acts next. Continuous reasoning (ReAct) makes this decision with an LLM at every step, which is flexible but costly; upfront planning makes it once, which is cheap but commits to a plan before the runtime is observed. We study this trade-off in a deployed assistant for programmatic advertising, whose specialist agents retrieve campaign data, answer from documentation, and propose changes to live campaigns. Over identical agents, we compare continuous reasoning, upfront planning, and Reasoning on Demand (RoD), which executes an upfront plan and invokes an LLM only when rules flag a runtime anomaly or before a consequential hand-off. On 400 queries executed live and scored by domain experts, RoD matches the cost of upfront planning and the quality of continuous reasoning, at about 40% lower cost and half the median latency of ReAct

## Key Contributions

- Reasoning on Demand: upfront plan + triggered LLM replanning beats continuous ReAct and fixed planning in a deployed multi-agent advertising assistant
- Published 2026-12-04

## Activation

reasoning, on, demand, for, production, multi, agent, assistan, utility-0.88
