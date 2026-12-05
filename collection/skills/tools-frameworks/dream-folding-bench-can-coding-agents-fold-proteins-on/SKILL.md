---
name: dream-folding-bench-can-coding-agents-fold-proteins-on
description: "Dream-Folding-Bench: Can Coding Agents Fold Proteins on Their Own?"
tags: [cs.AI, cs.CL]
source: arxiv
arxiv_id: 2612.05675
utility: 0.85
published: 2026-12-03
---

# Dream-Folding-Bench: Can Coding Agents Fold Proteins on Their Own?

**Authors:** 
**Published:** 2026-12-03
**arXiv:** [2612.05675](https://arxiv.org/abs/2612.05675)
**Categories:** cs.AI, cs.CL
**Utility Score:** 0.85

## Abstract

Over the past week, frontier AI labs and independent researchers have reported a series of results suggesting that general-purpose AI agents can draw on knowledge of proteins to perform tasks ranging from sequence understanding to protein design. These demonstrations leave a basic question open: how reliably can coding agents predict three-dimensional protein structures from amino acid sequences across a standardized set of targets? To answer this question, we introduce \textbf{Dream-Folding-Bench}, a benchmark that asks coding agents to predict all-atom structures under fixed time budgets without using auxiliary neural networks. We evaluate 12 frontier coding agents from Google, OpenAI, and Anthropic on CASP16 targets, with access to sequence and structure databases in the \emph{open-book} setting and without access to those databases in the \emph{closed-book} setting. The best agents, Fable 5.2, achieve a mean GDT\_TS of 56.9 in the open-book setting and 24.1 in the closed-book setting. With database access, agents approach AlphaFold~3 on targets with close structural templates, while their mean GDT\_TS falls below half of AlphaFold~3's on targets for which template search finds no match. We also find that the feedback from \textit{Rosetta} and the traditional force field barely outperforms random guessing when selecting the better of two attempts by the same agent during a session. Together, these results show that we have totally underestimated the power of coding agents 

## Key Contributions

- Dream-Folding-Bench: 12 frontier coding agents predict all-atom protein structures under fixed budgets without NNs - probing internalized scientific knowledge
- Published 2026-12-03

## Activation

dream, folding, bench, can, coding, agents, fold, proteins, on, utility-0.85
