---
name: intern-med-step-level-credit-assignment-for-medical
description: "Intern-Med: Step-Level Credit Assignment for Medic..."
tags: [cs.CL, cs.AI]
source: arxiv
arxiv_id: 2611.37274v1
utility: 0.97
published: 2026-11-27
---

# Intern-Med: Step-Level Credit Assignment for Medical Reasoning

**Authors:** Shuyun Yang, Rongzhao Zhang, Tao Yang, Yiran Wang, Xiangyu Li...
**Published:** 2026-11-27
**arXiv:** [2611.37274v1](https://arxiv.org/abs/2611.37274v1)
**Categories:** cs.CL, cs.AI
**Utility Score:** 0.97

## Abstract

Clinical reasoning is inherently structured: physicians gather evidence, form hypotheses, compare alternatives, and commit to decisions under uncertainty. Yet most approaches to medical specialization of large language models treat reasoning as flat text, supervising and optimizing it only at the trajectory level. We present Intern-Med, a medicine-specialized language model initialized from Intern-S2-Preview and developed through a progressive pipeline that brings structure to both supervision and optimization. Rather than modifying the underlying architecture, we construct knowledge-complete, step-delimited training data at scale, and optimize medical reasoning with MedState-GPO, a reinforcement learning algorithm that tracks the reasoning state of sampled responses against prompt-specific clinical checkpoints and assigns step-level credit according to each step's contribution to reasoning progress. On MedBench, a comprehensive benchmark for medical capability, Intern-Med attains a score of 62.4, a 10.6% relative improvement over its base model (56.4); as of November 2026, this score would place fourth on the official MedBench open-source leaderboard for large language models. On six additional medical benchmarks, it reaches an average accuracy of 84.1%, comparable to or exceeding the external models across the board. On general-purpose and math benchmarks, Intern-Med remains comparable to its base model, with a remaining gap to external models on MATH. These results indicat

## Key Contributions

- Novel research in cs.CL, cs.AI
- Published 2026-11-27

## Activation

internmed, steplevel, credit, assignment, medical, reasoning
