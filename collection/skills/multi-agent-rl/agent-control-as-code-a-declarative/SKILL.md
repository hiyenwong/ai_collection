---
name: agent-control-as-code-a-declarative
description: "Agent Control as Code: A Declarative Specification..."
tags: [cs.AI, cs.MA, cs.SE]
source: arxiv
arxiv_id: 2612.03493v1
utility: 0.97
published: 2026-12-02
---

# Agent Control as Code: A Declarative Specification for Cross-Plane Agent Governance

**Authors:** Jun He, Deying Yu
**Published:** 2026-12-02
**arXiv:** [2612.03493v1](https://arxiv.org/abs/2612.03493v1)
**Categories:** cs.AI, cs.MA, cs.SE
**Utility Score:** 0.97

## Abstract

Autonomous AI systems often scatter operational rules across reasoning harnesses, authorization gateways, coordination services, and execution targets. This normative fragmentation breaks cross-plane alignment, causing authority drift (admitting unauthorized actions) or discretion loss (blocking delegated ones). We introduce Agent Control as Code (ACaC), an implementation-independent contract over four primitives $N = (H, M, T, O)$: hard policies, mandates, defeasible tenets, and post-action obligations. ACaC unifies partial-observability correctness, compositional coverage, and scoped reasoning reuse with AST-derived contrastive refusals; under stated assumptions, we prove commitment-boundary coverage, draining safety, unified mode-indexed global safety, and conditional behavioral autonomy-loss reduction under preflight envelopes. Against independent oracles, native Cedar evaluation matches across 6,144 bounded states (5/5 defects caught; corroborated per policy via Z3 SMT), Python and TLA+/TLC model checking verify revocation, split-store recovery, draining, and global composition with zero violations (11,114 distinct TLC states; 9/9 Python and 5/5 TLC mutants caught), and four-process loopback execution records zero safety violations. In a live LLM study replayed from retained logs, prose-only rules triggered unnecessary escalations (19/25 on GPT-5.6, 6/25 on claude-fable-5), structured preflight eliminated them (0/25), and cumulative feedback reached 60/60 authorized reso

## Key Contributions

- Novel research in cs.AI, cs.MA
- Published 2026-12-02

## Activation

agent, control, code, declarative, specification, crossplane, agent, governance
