---
name: dog-sniffing-out-overconfidence-in-llm
description: "DoG: Sniffing Out Overconfidence in LLM Agents via..."
tags: [cs.AI, cs.CL, cs.LG]
source: arxiv
arxiv_id: 2612.03206v1
utility: 1.0
published: 2026-12-02
---

# DoG: Sniffing Out Overconfidence in LLM Agents via Post-hoc Trajectory Restructuring

**Authors:** Hyunjun Jeon, Dongha Lim, Kunwoong Kim, Daewon Choi, Jinwoo Shin
**Published:** 2026-12-02
**arXiv:** [2612.03206v1](https://arxiv.org/abs/2612.03206v1)
**Categories:** cs.AI, cs.CL, cs.LG
**Utility Score:** 1.0

## Abstract

The overconfidence of Large Language Model (LLM) agents poses a critical challenge to their reliable deployment for complex, high-stakes tasks. Current confidence estimation methods predominantly treat agent execution as a flat, time-ordered sequence. This oversimplification fundamentally fails to capture the complex logical dependencies, branching paths, error propagation, and tool interactions inherent in agentic reasoning. To address this, we introduce DAG of Grounds (DoG), a novel method for agent confidence estimation via post-hoc trajectory restructuring. By transforming linear trajectories into Directed Acyclic Graphs (DAGs), DoG explicitly maps the grounding of an agent's final answer to its intermediate reasoning steps and tool outputs. We evaluate DoG on three benchmarks (GAIA, GPQA, and HLE), which involve long-horizon reasoning and iterative tool use. DoG outperforms existing calibration methods designed for general LLM outputs, performs comparably to or better than methods specifically designed for agent trajectories, and remains well calibrated across different LLM backbones and tool settings when its calibrator is fit on each. Without refitting, its ranking of trajectories also transfers across benchmarks, backbones, and tool settings. Furthermore, we release an interactive diagnostic tool that offers interpretability for analyzing opaque failure modes. Together, these contributions establish a structured, graph-based paradigm for confidence estimation that "sn

## Key Contributions

- Novel research in cs.AI, cs.CL
- Published 2026-12-02

## Activation

sniffing, overconfidence, agents, posthoc, trajectory, restructuring
