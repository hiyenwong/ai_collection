---
name: the-right-solver-at-the-right-time
description: "The Right Solver at the Right Time: Amortised Nash Equilibrium Computation"
tags: [arxiv, multi-agent-rl]
source: arxiv
arxiv_id: 2611.38333
utility: 0.85
published: 2026-12-02
---

# The Right Solver at the Right Time: Amortised Nash Equilibrium Computation

**Authors:** Yaqi Sun, Julian Ma, Jing Peng, Claudia Garetto, David Mguni
**Published:** 2026-12-02
**arXiv:** [2611.38333](https://arxiv.org/abs/2611.38333)
**Utility Score:** 0.85
**Category:** multi-agent-rl

## Abstract

Efficient Nash equilibrium (NE) computation underpins applications in multi-agent learning, economics, and auctions, yet current pipelines typically make a static computational choice: they initialise a solve and then apply a fixed solver, or select a solver once for the game. We show that this misses structure at two levels: the most suitable solver can vary across games, and its suitability can change as optimisation unfolds. A method that is effective early may later stagnate, oscillate or cycle, while another becomes better suited to the evolving optimisation state; moreover, the quality of a warm start depends on the solver policy that follows it. We address these limitations with a three-layer framework for amortised NE computation: a frozen behavioural representation provides solver-relevant game context, a controller-aware equivariant initialiser learns where to start, and a state-dependent controller selects the solver mechanism at the beginning of the solve and revises that choice as the realised trajectory evolves.

## Key Points

- Amortized Nash equilibrium computation selects solver dynamically as optimization unfolds

## Activation

the, right, solver, at, the, right, time, 2611.38333
