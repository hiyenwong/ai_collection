---
name: code-as-orchestration-self-evolving-multi-agent-collaboration
description: "Code as Orchestration: Self-Evolving Multi-Agent C..."
tags: [cs.MA]
source: arxiv
arxiv_id: 2612.03504v1
utility: 0.87
published: 2026-12-02
---

# Code as Orchestration: Self-Evolving Multi-Agent Collaboration through Executable Scripts

**Authors:** Xuanwei Hu, Ziyin Qiu, Hanjun Wang, Rui Wang, Yiran Zhao...
**Published:** 2026-12-02
**arXiv:** [2612.03504v1](https://arxiv.org/abs/2612.03504v1)
**Categories:** cs.MA
**Utility Score:** 0.87

## Abstract

Solving complex tasks with multiple agents requires orchestration that explicitly specifies how agents interact and can be revised in response to execution feedback. Predefined workflows organize agent collaboration through explicit but fixed coordination rules, while runtime delegation allows adaptation but makes the overall control flow harder to inspect and validate in advance. Therefore, we introduce COS (Code as Orchestration System), which expresses the coordination of each task as a script that specifies agent invocation, control flow, and information exchange and is executed directly by a runtime, making the orchestration interpretable and easier to revise. When the accumulated evidence does not support the candidate answer, COS diagnoses the failure from execution traces and regenerates the script, while a fact store carries reviewed findings across rounds. Each regeneration is thus explicit in the code and traceable to the diagnosed failure, with changes limited to the orchestration strategy. Evaluated on four benchmarks spanning deep research and scientific reasoning against ReAct, Frontier Agent, and DeepSeek Harness using the same base model, COS outperforms all three baselines on BrowseComp and FrontierScience-Research, reaching 89.65% and 53.33% and exceeding the strongest baselines by 2.37 and 21.67 percentage points, respectively.

## Key Contributions

- Novel research in cs.MA
- Published 2026-12-02

## Activation

code, orchestration, selfevolving, multiagent, collaboration, through, executable, scripts
