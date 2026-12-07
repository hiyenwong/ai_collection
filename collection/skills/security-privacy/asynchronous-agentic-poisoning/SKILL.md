---
name: asynchronous-agentic-poisoning
description: "Asynchronous Agentic Poisoning"
tags: [cs.LG]
source: arxiv
arxiv_id: 2612.06851v1
utility: 0.88
published: 2026-12-04
---

# Asynchronous Agentic Poisoning

**Authors:** Guangnian Wan, Shizun Wang, Qi Li, Xinchao Wang
**Published:** 2026-12-04
**arXiv:** [2612.06851v1](https://arxiv.org/abs/2612.06851v1)
**Categories:** cs.LG
**Utility Score:** 0.88

## Abstract

LLM agents are increasingly studied as systems that can self-evolve during deployment. A representative mechanism for realizing self-evolution is memory evolution, where agents maintain evolving memories derived from previous tasks and condition future inference on their memory. Although memory evolution is intended to improve agent performance, it also creates a feedback loop in which model-generated content can persist across tasks and influence future decisions. We study this loop as a delayed attack channel for memory-evolving agents. We introduce asynchronous agentic poisoning, a provider-side threat in which a malicious provider releases a model that appears safe under fresh-context evaluation but exhibits unsafe behavior after self-evolving through memory evolution. We realize this threat by fine-tuning the released model to silently embed hidden markers into its otherwise normal 

## Key Contributions

- Asynchronous agentic poisoning: memory-evolution feedback loops are a delayed attack channel - poisoned provider content persists across tasks and resurfaces in later decisions
- Published 2026-12-04

## Activation

asynchronous, agentic, poisoning, utility-0.88
