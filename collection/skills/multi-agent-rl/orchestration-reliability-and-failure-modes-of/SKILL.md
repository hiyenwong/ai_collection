---
name: orchestration-reliability-and-failure-modes-of
description: "Orchestration reliability and failure modes of too..."
tags: [cs.AI, cs.CL]
source: arxiv
arxiv_id: 2611.41691v1
utility: 0.87
published: 2026-11-30
---

# Orchestration reliability and failure modes of tool-using LLM agents for manufacturing decision support

**Authors:** Olabode Ajenifujah, Zhiqiao Dong, Baris Erol, Hassan Ghassemi-Armaki, Alp Ozdemir...
**Published:** 2026-11-30
**arXiv:** [2611.41691v1](https://arxiv.org/abs/2611.41691v1)
**Categories:** cs.AI, cs.CL
**Utility Score:** 0.87

## Abstract

Large language model (LLM) agents that call external tools are increasingly proposed for manufacturing decision support, yet little is known about how reliably they orchestrate an existing monitoring pipeline, how they fail, and what they cost. We present a process-agnostic evaluation harness that wraps a fixed monitoring model in a tool interface and grades answers by exact match against a reference computed from that model, so that failures are attributed to the agent's orchestration rather than to its tools, without a human or model judge. We demonstrate the harness on an ultrasonic metal welding pipeline that classifies tool condition (a maintenance decision) and surface condition (a factor in quality control) from multi-sensor signals, benchmarking six API-hosted LLM agents from two vendors in July 2026 on batch-level tasks such as selecting the most worn cycle and finding the first non-nominal cycle. Correctness on the six tasks ranged from 39% to 100% across models. In a trace-level audit of 72 attempts, all 15 failures arose in orchestration, through incomplete cohort coverage, answers naming the first listed cycle after all cycles were loaded at once, or fabricated arguments to a zero-argument tool followed by an answer despite the resulting errors, and several recurred across replicates. The model-group pattern was stable across a 27-prompt sensitivity sweep, and enabling extended thinking produced no accuracy gain on already-saturated tasks. Per-task cost spanned r

## Key Contributions

- Novel research in cs.AI, cs.CL
- Published 2026-11-30

## Activation

orchestration, reliability, failure, modes, toolusing, agents, manufacturing, decision, support
