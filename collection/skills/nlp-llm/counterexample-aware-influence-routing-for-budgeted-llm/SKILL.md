---
name: counterexample-aware-influence-routing-for-budgeted-llm
description: "Counterexample-Aware Influence Routing for Budgeted LLM Reasoning"
tags: [cs.AI, cs.CL]
source: arxiv
arxiv_id: 2612.05356
utility: 0.87
published: 2026-12-03
---

# Counterexample-Aware Influence Routing for Budgeted LLM Reasoning

**Authors:** Yi Zhang, Qiang Song, Cheying Li, Rui Xu...
**Published:** 2026-12-03
**arXiv:** [2612.05356](https://arxiv.org/abs/2612.05356)
**Categories:** cs.AI, cs.CL
**Utility Score:** 0.87

## Abstract

Test-time reasoning methods usually spend additional computation by sampling more complete solutions or repeatedly rewriting an entire chain of thought. This allocation is wasteful when a small number of intermediate claims dominate the final answer. We introduce CAIR, a test-time algorithm that represents a draft solution as a directed acyclic claim graph, estimates both the probability that each claim is wrong and its downstream influence, and routes a limited verification budget toward claims with the largest expected error reduction per token. Instead of asking a model whether a step "looks correct," CAIR generates a targeted counterexample probe. A failed claim triggers local rollback and regeneration of only its dependent subgraph; a surviving claim receives a Bayesian confidence update. We show that the idealized budget-allocation objective is monotone submodular, giving greedy ro

## Key Contributions

- CAIR: budgeted test-time verification routed by claim-graph error probability x downstream influence; tokens go to claims with largest expected error reduction per token
- Published 2026-12-03

## Activation

counterexample, aware, influence, routing, for, budgeted, llm, utility-0.87
