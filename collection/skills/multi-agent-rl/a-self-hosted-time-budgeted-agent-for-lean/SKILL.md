---
name: a-self-hosted-time-budgeted-agent-for-lean
description: "A Self-Hosted, Time-Budgeted Agent for Lean Proof ..."
tags: [cs.AI]
source: arxiv
arxiv_id: 2611.41820v1
utility: 0.85
published: 2026-11-30
---

# A Self-Hosted, Time-Budgeted Agent for Lean Proof Refactoring with an Open-Weight Model

**Authors:** Ke Zhang, Pengzhen Lin, Zhouxing Shi, Maziar Raissi
**Published:** 2026-11-30
**arXiv:** [2611.41820v1](https://arxiv.org/abs/2611.41820v1)
**Categories:** cs.AI
**Utility Score:** 0.85

## Abstract

We describe our open-track entry in the Lean Refactor Arena, a general LLM agent harness for formal theorem proving and proof refactoring rather than a trained model: it applies to any Lean 4 proof (including Mathlib-based projects), and its prompts contain no proof techniques or content written for particular problems. A single open-weight LLM, Qwen3.8-Flash-Next in its FP8 release without fine-tuning, is served with vLLM on four A100 80 GB GPUs and drives one tool-calling agent per problem, while the node's CPUs compile, measure and search around it. The agent edits the reference proof through tools that compile and score it in the problem's own Lean project, and every valid proof is kept as a scored candidate. Each problem runs a discovery and then a refinement phase; long conversations are rebuilt from checkpoints, model-free passes improve the best candidate, and the final choice compiles candidates on every Lean version the problem lists. All problems run concurrently in one job that ends within the 48-hour limit, setup included (the submitted proofs took 47.8 hours from the first setup step, selection included). Self-hosting on A100 required three compatibility fixes, and the context length at which a conversation is rebuilt has a sweet spot: shorter contexts score less per request, while longer ones overflow the GPU KV cache and evict cached prefixes at 60 concurrent problems (at 80k, throughput falls from about 1,700 to 530 output tokens/s). The submitted run uses 60

## Key Contributions

- Novel research in cs.AI
- Published 2026-11-30

## Activation

selfhosted, timebudgeted, agent, lean, proof, refactoring, openweight, model
