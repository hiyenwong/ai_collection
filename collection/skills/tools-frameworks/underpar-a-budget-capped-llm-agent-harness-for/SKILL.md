---
name: underpar-a-budget-capped-llm-agent-harness-for
description: "UnderPar: A Budget-Capped LLM Agent Harness for Lean Proof Optimization"
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.07926v1
utility: 0.86
published: 2026-12-04
---

# UnderPar: A Budget-Capped LLM Agent Harness for Lean Proof Optimization

**Authors:** Xinyu Guo, Zelin Zhao, Cassie S. Mitchell, Yongxin Chen
**Published:** 2026-12-04
**arXiv:** [2612.07926v1](https://arxiv.org/abs/2612.07926v1)
**Categories:** cs.AI
**Utility Score:** 0.86

## Abstract

We present UnderPar, our entry to the closed-source track of the Lean Refactor Arena. It shortens Lean 4 proofs and reduces their elaboration cost while preserving their statements, under a model budget of USD 3 per problem at OpenRouter list prices. Three agents using Claude Opus 5.5 propose patches. A patch must compile on every listed toolchain and improve the local score. The harness rests on three ideas. First, the delta conversation: within a cached conversation, later turns append only new information. Across two successive runs on the same 47 problems, the run with delta conversations used 24% more input tokens per call at about 10% lower mean input cost. Uncached input billed at the standard rate fell from 5,793 to 175 tokens per call. Second, a rule-based search that calls no model: eight families of text edits, each kept only if Lean accepts it and the score rises, lift the me

## Key Contributions

- UnderPar: USD 3/problem Lean proof optimization harness - delta conversations (append-only new info in cached conversations) beat full-history contexts
- Published 2026-12-04

## Activation

underpar, a, budget, capped, llm, agent, harness, for, utility-0.86
