---
name: when-to-end-which-to-invoke-next
description: "When to End, Which to Invoke Next: Transition-Aware Tokenized Procedural Memory "
tags: [arxiv, nlp-llm]
source: arxiv
arxiv_id: 2612.01955
utility: 0.95
published: 2026-12-02
---

# When to End, Which to Invoke Next: Transition-Aware Tokenized Procedural Memory for LLMs

**Authors:** Ruochen Cui, Qianqian Xu, Shilong Bao, Boyu Han, Zhiyong Yang, Qingming Huang
**Published:** 2026-12-02
**arXiv:** [2612.01955](https://arxiv.org/abs/2612.01955)
**Utility Score:** 0.95
**Category:** nlp-llm

## Abstract

One-Token Procedural Memory TokMem has recently emerged as a parameter-efficient paradigm for storing and reusing task-solving procedures in large language models (LLMs), where each procedure is encoded as a compact memory token. This paper investigates a more challenging scenario in which a LLM must reliably orchestrate a sequence of consecutive procedure recalls within a single generation. We identify a fundamental limitation of TokMem-style procedure chaining: while memory tokens provide explicit entry points to individual procedures, the transitions between procedures remain implicit. This overlooked handoff mechanism causes next-procedure selection to become increasingly fragile as procedural chains grow longer. To address this issue, we propose Transition-Aware Procedural Memory (TapMem), a lightweight framework that explicitly models inter-procedure handoffs. The key insight behind TapMem is to formulate each procedure transition as a boundary-conditioned selection problem. Since the next procedure should be selected only after the current procedure-guided span ends, TapMem first introduces Explicit Termination Signal, to make this completion boundary observable.

## Key Points

- Transition-aware tokenized procedural memory: orchestrates sequences of memory-token procedure recalls in one generation

## Activation

when, to, end, which, to, invoke, next, 2612.01955
