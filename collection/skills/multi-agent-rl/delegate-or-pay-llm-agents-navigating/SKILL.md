---
name: delegate-or-pay-llm-agents-navigating
description: "Delegate or Pay: LLM Agents Navigating Knowledge G..."
tags: [cs.IR, cs.AI]
source: arxiv
arxiv_id: 2611.37204v1
utility: 0.99
published: 2026-11-27
---

# Delegate or Pay: LLM Agents Navigating Knowledge Graphs with Decision Models

**Authors:** Riccardo Terrenzi
**Published:** 2026-11-27
**arXiv:** [2611.37204v1](https://arxiv.org/abs/2611.37204v1)
**Categories:** cs.IR, cs.AI
**Utility Score:** 0.99

## Abstract

In agentic knowledge graph question answering (KGQA), an LLM agent finds the answer to a question by navigating the graph step by step, reading the relations of each entity it visits and the facts they lead to. Since the LLM both directs the search and reads everything it returns, it carries the whole load on its own. Yet much of this load results in wasted tokens, because many entities have hundreds of relations, and choosing the ones that fit the question is often too trivial to deserve an expensive LLM. Existing approaches still leave these choices to the LLM and only control how much it reads, either pruning the candidates at the risk of discarding the answer, or showing them all and paying for every token. We propose a third option and delegate the choices to a decision model. Such a model is well suited to this task, as it understands the context like an LLM and chooses among given options, such as which relation fits or whether a row meets a condition, at a fraction of the cost. In our agent, an LLM navigator plans the search through four tools and sees only a compact summary of each result, while the decision model behind the tools does the reading. Evaluations on four Freebase benchmarks indicated that our agent achieves performance comparable to Search-on-Graph, the strongest training-free agent, while its LLM reads 4 to 6 times fewer tokens. The larger the neighborhoods it explores, the larger the saving.

## Key Contributions

- Novel research in cs.IR, cs.AI
- Published 2026-11-27

## Activation

delegate, agents, navigating, knowledge, graphs, decision, models
