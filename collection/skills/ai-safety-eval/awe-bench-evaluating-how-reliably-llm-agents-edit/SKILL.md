---
name: awe-bench-evaluating-how-reliably-llm-agents-edit
description: "AWE-bench: Evaluating How Reliably LLM Agents Edit Language Model Weights"
tags: [cs.AI, cs.LG]
source: arxiv
arxiv_id: 2612.06726v1
utility: 0.87
published: 2026-12-04
---

# AWE-bench: Evaluating How Reliably LLM Agents Edit Language Model Weights

**Authors:** Chi Liu, Xin Chen, Yuchuan Weng, Fangbo Tu...
**Published:** 2026-12-04
**arXiv:** [2612.06726v1](https://arxiv.org/abs/2612.06726v1)
**Categories:** cs.AI, cs.LG
**Utility Score:** 0.87

## Abstract

Single demonstrations show that an LLM agent can repair a language model by editing its weights, but not how often this works or how far a result can be trusted. We introduce AWE-bench, a benchmark in which an editor LLM edits Qwen3.5-0.8B through a sandboxed Python kernel and a forward-pass tool, without gradients. A run succeeds only if its edit closes at least three quarters of the gap to a reference edit, passes the task's preservation gates, and breaks no rule, as judged by an LLM panel (a panel's label, not a person's). Twelve editors made 69 runs on three tasks, and success is rare: 10 runs close three quarters of the gap, 4 also pass every numeric gate, and 1 passes the strict audit. All numeric successes come from 3 editors, claude-opus-5-5, claude-sonnet-5-5 and gpt-5.6-terra, and the only pre-registered comparison that holds is claude-sonnet-5-5 over claude-haiku-5-5, which it

## Key Contributions

- AWE-bench: LLM agents editing model weights via sandboxed kernel + forward-pass tool succeed rarely (10/69 strict-gate runs) - weight-editing reliability is measurable
- Published 2026-12-04

## Activation

awe, bench, evaluating, how, reliably, llm, agents, edit, utility-0.87
