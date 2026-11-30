---
name: chiparc-auditable-multi-agent-rtl-generation-repair
description: "ChipArc: Auditable Multi-Agent RTL Generation, Rep..."
tags: [cs.AR, cs.AI, cs.MA]
source: arxiv
arxiv_id: 2611.37679v1
utility: 0.85
published: 2026-11-27
---

# ChipArc: Auditable Multi-Agent RTL Generation, Repair and Optimization with Verifier-Gated Memory

**Authors:** Kaili Wang, Ben Stoffelen, Alejandra Lopez de Aberasturi Gomez, Diederik M. Roijers, Ludovic Denoyer...
**Published:** 2026-11-27
**arXiv:** [2611.37679v1](https://arxiv.org/abs/2611.37679v1)
**Categories:** cs.AR, cs.AI, cs.MA
**Utility Score:** 0.85

## Abstract

Register-transfer level (RTL) code must be both functionally correct and physically efficient in timing, area, and energy, yet LLM-based RTL agents draft plausible designs without being able to certify correctness or reliably guide repair. We present ChipArc, an auditable multi-agent framework in which models propose RTL and diagnose failures while a deterministic controller verifies each candidate and promotes only strictly verified improvements, recording every decision for offline audit. A key design choice is a single verifier-gated global memory shared across concurrent agents: each stores a bounded record of an evaluated repair (hypothesis, change, and verifier-measured outcome), so agents reuse one another's verified experiences across tasks, while excluding current-task and hidden assets (e.g., golden references). Using Kimi K3, ChipArc solves 89 of 92 tasks in CVDP's non-commercial agentic code-generation subset at the lowest mean model cost per pass among the evaluated systems. On the 43 verifier-valid ChipBench Verilog-generation tasks, it solves a mean of 38 tasks, compared with 34 for ACE-RTL and 27 for MAGE. A controlled ablation shows the shared memory raises repair coverage by about 12%. Finally, we carry the same verifier-controlled discipline all the way to physical optimization of a GCD/RSA accelerator, reporting reductions in area, delay, and energy; a bounded formal gate also exposes a protocol bug that both the functional harness and a separate 24-test r

## Key Contributions

- Novel research in cs.AR, cs.AI
- Published 2026-11-27

## Activation

chiparc, auditable, multiagent, generation, repair, optimization, verifiergated, memory
