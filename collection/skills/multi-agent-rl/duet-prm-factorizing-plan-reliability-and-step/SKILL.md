---
name: duet-prm-factorizing-plan-reliability-and-step
description: "Duet-PRM: Factorizing Plan Reliability and Step Correctness in Process Reward Mo"
tags: [arxiv, multi-agent-rl]
source: arxiv
arxiv_id: 2612.02167
utility: 0.88
published: 2026-12-02
---

# Duet-PRM: Factorizing Plan Reliability and Step Correctness in Process Reward Models

**Authors:** Zhimin Lin, Morunliu Yang, Chen Zhong, Juntao Li, Min Zhang
**Published:** 2026-12-02
**arXiv:** [2612.02167](https://arxiv.org/abs/2612.02167)
**Utility Score:** 0.88
**Category:** multi-agent-rl

## Abstract

Process reward models (PRMs) provide fine-grained supervision for multi-step reasoning, but most existing approaches collapse different sources of reasoning failure into a single step-level reward. We identify this issue as plan-step conflation: an incorrect trajectory may arise either from an unreliable plan or from incorrect execution of an otherwise reasonable plan. To address this, we propose Duet-PRM, a generative PRM that separately predicts plan-level reliability and step-level correctness. We construct the required factorized supervision through a fully automated pipeline based on multiple independent executions, without human annotation or auxiliary LLMs. Across four mathematical reasoning benchmarks, the two reward signals provide complementary information, and their combination consistently improves chain discrimination and Best-of-N selection over either component alone. Duet-PRM achieves the highest average Best-of-8 accuracy of 63.4% among the evaluated PRMs, closing 14.0% of the remaining gap between majority voting and oracle accuracy, nearly twice the 7.4% achieved by the strongest competing PRM.

## Key Points

- Duet-PRM factorizes plan reliability vs step execution correctness in process reward models

## Activation

duet, prm, factorizing, plan, reliability, and, step, 2612.02167
