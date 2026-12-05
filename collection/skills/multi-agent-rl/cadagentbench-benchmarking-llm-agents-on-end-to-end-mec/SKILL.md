---
name: cadagentbench-benchmarking-llm-agents-on-end-to-end-mec
description: "CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows"
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.06015
utility: 0.86
published: 2026-12-03
---

# CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows

**Authors:** 
**Published:** 2026-12-03
**arXiv:** [2612.06015](https://arxiv.org/abs/2612.06015)
**Categories:** cs.AI
**Utility Score:** 0.86

## Abstract

Large language model (LLM) agents show strong promise for automating mechanical part development, from reading drawings and standards to computer-aided design and physics simulation. However, existing benchmarks remain fragmented, mostly testing single-turn shape generation without structural physics or relying on model-based judges. We introduce CADAgentBench, an agentic benchmark for end-to-end mechanical engineering workflows across closed-ended reconstruction and open-ended structural design optimization. Each task provides an interactive sandbox with 3D rendering and an in-loop solver, while an isolated rule-based verifier grades true-scale geometry and unseen load checks. We ground 200 public tasks in real industrial parts and published standards, perturbing dimensions to limit reliance on prior knowledge and verifying task solvability. We benchmark 11 frontier LLM agents, finding that the strongest achieves 75.0% overall and different model families lead two different tracks. Trajectory analysis further reveals that dense drawings remain hard despite 3D rendering, whereas design agents overfit in-loop checks and fail the final judge. These findings provide practical guidance for the broader research community.

## Key Contributions

- CADAgentBench: 200-task interactive sandbox benchmarking LLM agents end-to-end on mechanical CAD workflows with in-loop solver and rule-based true-scale verifier
- Published 2026-12-03

## Activation

cadagentbench, benchmarking, llm, agents, on, end, to, end, mec, utility-0.86
