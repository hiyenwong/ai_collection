---
name: agentic-aerospace-engineering-design-case-study-using
description: "Agentic Aerospace Engineering Design Case Study Using GenAI Workbench"
tags: [cs.AI, cs.CE, cs.MA]
source: arxiv
arxiv_id: 2612.04639
utility: 0.85
published: 2026-12-02
---

# Agentic Aerospace Engineering Design Case Study Using GenAI Workbench

**Authors:** 
**Published:** 2026-12-02
**arXiv:** [2612.04639](https://arxiv.org/abs/2612.04639)
**Categories:** cs.AI, cs.CE, cs.MA
**Utility Score:** 0.85

## Abstract

Large language model (LLM) agents that revise engineering designs are evaluated against simulators, yet scores rarely state the task demand measured or the budget spent. This paper presents the GenAI Workbench (GAIW), in which planner, generator, critic, and runner roles carry out three separately scored tasks on rocket designs, namely unaided apogee prediction, design generation, and repair of a seeded stability failure, with all simulation delegated to the RocketPy flight simulator. Six open-weight model configurations were evaluated on 66 tasks under independently varied LLM-token and simulator-call budgets, for 5,940 runs in total. First, when asked for the number before any working, five configurations show no clear pass-rate advantage over a constant guess in apogee prediction under a 10% tolerance. One reasoning model passes 34 of 66 runs at about 35,000 tokens per prediction. Second, the 72-billion-parameter model ends 51 of 66 generation runs with a passing design, but the generation task definition left the drag coefficients to the model, a gap that was found by auditing every accepted design. On re-simulation with the task's drag, 16 of those 51 designs still pass, against 6 of its 66 first proposals. Repair, which drag does not affect, passes in 65 of 66 runs. Third, rankings depend on the token budget under fixed thinking allowances. Fourth, the smallest model and a 4-bit export submit rockets assembled in reverse in most generation simulator calls. Measured toke

## Key Contributions

- GenAI Workbench: budget-aware scoring of aerospace design agents (apogee prediction, generation, repair) across 66 tasks x 6 models, 5,940 runs on RocketPy
- Published 2026-12-02

## Activation

agentic, aerospace, engineering, design, case, study, using, utility-0.85
