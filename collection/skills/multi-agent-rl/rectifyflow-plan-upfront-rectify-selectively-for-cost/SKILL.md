---
name: rectifyflow-plan-upfront-rectify-selectively-for-cost
description: "RectifyFlow: Plan Upfront, Rectify Selectively for Cost-Efficient Edge-Cloud Too"
tags: [arxiv, multi-agent-rl]
source: arxiv
arxiv_id: 2612.01860
utility: 0.95
published: 2026-12-02
---

# RectifyFlow: Plan Upfront, Rectify Selectively for Cost-Efficient Edge-Cloud Tool-Using Agents

**Authors:** Weixiang Han, Linzhuang Zou, Yi Liu, Chenyang Si, Cong Wang, Caifeng Shan, Yueming Lyu
**Published:** 2026-12-02
**arXiv:** [2612.01860](https://arxiv.org/abs/2612.01860)
**Utility Score:** 0.95
**Category:** multi-agent-rl

## Abstract

Tool-using agents increasingly rely on cloud LLMs to execute complex multi-step workflows, but repeated LLM calls incur substantial monetary cost. Edge-side small models (SMs) offer a cheaper alternative, yet their weaker reasoning can compromise execution quality. Edge-cloud collaboration therefore promises a better quality--cost trade-off, but existing approaches remain inefficient for tool use: iterative execution triggers frequent cloud interactions, while local decision errors can propagate through dependent operations and cause costly replanning. We propose RectifyFlow, a cost-efficient edge--cloud framework that minimizes cloud involvement while containing edge-side execution errors. First, Dual-View Plan Construction produces structured plans that guide the edge SM through multiple dependent operations with limited cloud intervention, avoiding repeated cloud reasoning during execution. Second, when execution deviates from the plan, Dependency-Aware Plan Rectification identifies the deviation source, traces its downstream impact, and selectively repairs only the affected plan components, rather than regenerating the entire plan.

## Key Points

- RectifyFlow: edge-cloud tool-using agents plan upfront with small model, rectify selectively to cut cloud LLM cost

## Activation

rectifyflow, plan, upfront, rectify, selectively, for, cost, 2612.01860
