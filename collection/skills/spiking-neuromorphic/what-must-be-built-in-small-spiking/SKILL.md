---
name: what-must-be-built-in-small-spiking
description: "What must be built in? Small spiking networks learning $4\times4$ Sudoku across "
tags: [arxiv, spiking-neuromorphic]
source: arxiv
arxiv_id: 2611.41343
utility: 0.85
published: 2026-12-02
---

# What must be built in? Small spiking networks learning $4\times4$ Sudoku across levels of skill encapsulation

**Authors:** Shuyao Gao, Minghao Huang (aSSIST University, Seoul, South Korea)
**Published:** 2026-12-02
**arXiv:** [2611.41343](https://arxiv.org/abs/2611.41343)
**Utility Score:** 0.85
**Category:** spiking-neuromorphic

## Abstract

Hand-wired spiking networks can solve Sudoku, but their constraints are designed, not learned. We ask how much of a solver must be built in before a small spiking network can learn the rest. In $4\times4$ Sudoku every uniquely solvable puzzle yields to waves of single-candidate inference, which gives an exact difficulty scale. With learning rates tuned for every network on held-out validation grids, and tested on solution grids never seen in training, a learned one-wave operator inside a provided loop solves 98.7% of puzzles. Keeping the loop but training on full solutions, or giving internal recurrence the same per-wave targets, each reaches 69%; networks that output full solutions largely recall training grids and fail mainly on the grid type that admits deep puzzles. Non-spiking counterparts show the same ordering, although with clean input per-wave targets and internal recurrence come within 6 points of the provided loop. Under feedback alone, a spiking policy that can represent a zero-lookahead rule learns it to 61% from outcome reward and to 90% from rule-aligned reward. The spiking operator matches its non-spiking counterparts on clean input.

## Key Points

- Small spiking networks learn 4x4 Sudoku given varying levels of built-in skill encapsulation

## Activation

what, must, be, built, in, small, spiking, 2611.41343
