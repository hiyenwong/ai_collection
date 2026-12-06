---
name: signals-not-verdicts-stateful-runtime-protection-for
description: "Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents"
tags: [cs.CR, cs.AI]
source: arxiv
arxiv_id: 2612.06137
utility: 0.86
published: 2026-12-03
---

# Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents

**Authors:** Tiancheng Zhu, Mingjie Chen, Mingxue Zhang, Tian Gao...
**Published:** 2026-12-03
**arXiv:** [2612.06137](https://arxiv.org/abs/2612.06137)
**Categories:** cs.CR, cs.AI
**Utility Score:** 0.86

## Abstract

Tool-using agents run multi-step workflows under varying risk tolerances, yet existing monitors couple context handling with verdict generation: growing or truncated transcripts drop early constraints and raise false alarms, while slow autoregressive decoding hardcodes one blocking policy. We present PrismGuard, a runtime protection framework built around structured risk signals rather than monolithic verdicts. A State Tracker incrementally summarizes confirmed history into two isolated, verdict-free fields: Task Intent (user goals and restrictions) and Execution Environment (action progress and source-tagged observations), keeping pending tool arguments literal. A question-conditioned Signal Guard reads this state, the pending call, and typed safety questions in one forward pass, scoring all legal answer options in parallel with zero decoded tokens. Deterministic rules combine these sig

## Key Contributions

- PrismGuard: runtime protection for tool-using agents via structured risk signals (task intent + execution environment) instead of monolithic verdicts over truncated transcripts
- Published 2026-12-03

## Activation

signals, not, verdicts, stateful, runtime, protection, for, utility-0.86
