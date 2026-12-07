---
name: what-are-we-actually-measuring-a-harness
description: "What Are We Actually Measuring? A Harness Sensitivity Audit (HSA) for Agent Benchmarks"
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.06911v1
utility: 0.88
published: 2026-12-04
---

# What Are We Actually Measuring? A Harness Sensitivity Audit (HSA) for Agent Benchmarks

**Authors:** Rohith Nama, Sai Muralidhar Jayanti, Mohammad Rostami, Rahul Nama...
**Published:** 2026-12-04
**arXiv:** [2612.06911v1](https://arxiv.org/abs/2612.06911v1)
**Categories:** cs.AI
**Utility Score:** 0.88

## Abstract

Agents are judged by one task success rate (TSR) under one harness, the scaffold that sits around a model in an agent. Harnesses differ across deployments, and some choices decide whether answers rest on observed data and whether failed calls are retried. We propose the Harness Sensitivity Audit (HSA), a reusable protocol that changes one harness setting at a time (19 changes in seven categories) and reads the TSR alongside four behaviours: the tools the agent calls (route), whether its values come from data it saw (grounding), whether it re-checks failures (verification) and whether it gets missing data back (recovery). A change counts only if it moves the TSR beyond reruns of the unchanged harness. We run HSA on SOP-Bench across 11 models from five families and find that effect sizes differ by model. Listed after the real tools, thirty look-alike tools lower the TSR by up to 9pp (24pp 

## Key Contributions

- Harness Sensitivity Audit: 19 harness-setting changes in 7 categories shift agent success and route/grounding/verification behaviors - benchmark scores are harness properties, not model properties
- Published 2026-12-04

## Activation

what, are, we, actually, measuring, a, harness, utility-0.88
