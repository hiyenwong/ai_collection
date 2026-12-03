---
name: race-rule-evolving-agentic-context-engineering
description: "RACE: Rule-evolving Agentic Context Engineering..."
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.03366v1
utility: 0.98
published: 2026-12-02
---

# RACE: Rule-evolving Agentic Context Engineering

**Authors:** Zihao Chen, Xiangyue Zhao, Peilin Zhao
**Published:** 2026-12-02
**arXiv:** [2612.03366v1](https://arxiv.org/abs/2612.03366v1)
**Categories:** cs.AI
**Utility Score:** 0.98

## Abstract

Large language model agents can solve increasingly complex tool-using tasks, yet adapting them to specialized domains remains difficult when model weights are fixed and task-specific supervision is limited. Recent context optimization methods improve agents by updating external prompts or playbooks based on past executions. However, existing methods often either rewrite monolithic playbooks, which risks eroding domain knowledge, or accumulate new guidance in an append-only manner, which inflates context length and dilutes relevant guidance. We introduce \textsc{RACE} (Rule-evolving Agentic Context Engineering), a framework that reconceptualizes playbook maintenance as rule-level evolutionary optimization: each rule is treated as an individual with empirically estimated utility, and the playbook evolves through principled variation, evaluation, and selection. Concretely, tree-structured rollouts expose contrastive behavioral evidence across execution branches for extracting reusable rule-level insights, an Upper Confidence Bound (UCB)-guided leave-out valuation estimates each rule's empirical utility, and a gated protocol ensures that only beneficial edits survive. We evaluate \textsc{RACE} on three specialized tasks: our newly introduced \textsc{GDVBench}, a benchmark grounded in Gene-Disease Validity curation that requires agents to extract experimental evidence from scientific papers following expert-defined criteria; biomedical search-based question answering, where agents

## Key Contributions

- Novel research in cs.AI
- Published 2026-12-02

## Activation

race, ruleevolving, agentic, context, engineering
