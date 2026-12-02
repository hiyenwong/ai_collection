---
name: when-local-guarantees-do-not-compose-orchestrating
description: "When Local Guarantees Do Not Compose: Orchestrating Agentic Workflows under Shar"
tags: [arxiv, multi-agent-rl]
source: arxiv
arxiv_id: 2611.39149
utility: 0.95
published: 2026-12-02
---

# When Local Guarantees Do Not Compose: Orchestrating Agentic Workflows under Shared Resource Constraints

**Authors:** Himel Dev, Tanmoy Sen, Sabid Bin Habib Pias, Madhusudan Basak, Joy Ghosh, Bashima Islam
**Published:** 2026-12-02
**arXiv:** [2611.39149](https://arxiv.org/abs/2611.39149)
**Utility Score:** 0.95
**Category:** multi-agent-rl

## Abstract

Agentic systems answer a request by composing separately built components, and a guarantee that holds for each component need not hold for their composition when the components draw on a shared, uncertain resource. We study this problem in travel planning, where an itinerary planner, a budget planner and a packing system are each sound alone but together spend one budget. On 2,728 requests over 88 trips, running them in sequence breaks a shared limit for 20.7% of the budgeted requests that have a feasible plan. Frontier language models orchestrating the same capabilities exceed the money limit in 15-30% of cases, even with a verifier that rechecks plans on the agent's own cost scenarios; certifying their plans on fresh scenarios removes these overruns but leaves a valid plan for only 32-41% of the requests that have one. We report on an orchestrator that composes the three capabilities unchanged. A slack gate estimates from one joint cost model whether a shared resource is at risk, only the components that draw on such a resource are solved jointly, and every released plan is certified on cost scenarios independent of the gate's sample.

## Key Points

- Shows per-component agent guarantees break under shared resource constraints; orchestration must manage global budgets

## Activation

when, local, guarantees, do, not, compose, orchestrating, 2611.39149
