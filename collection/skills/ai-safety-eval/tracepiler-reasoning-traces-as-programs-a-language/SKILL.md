---
name: tracepiler-reasoning-traces-as-programs-a-language
description: "Tracepiler: Reasoning Traces as Programs: A Language and Checked Verdicts for Natural-Language Reasoning"
tags: [cs.PL, cs.AI, cs.LO]
source: arxiv
arxiv_id: 2612.05963
utility: 0.86
published: 2026-12-03
---

# Tracepiler: Reasoning Traces as Programs: A Language and Checked Verdicts for Natural-Language Reasoning

**Authors:** Yeqi Gao, Xujie Si
**Published:** 2026-12-03
**arXiv:** [2612.05963](https://arxiv.org/abs/2612.05963)
**Categories:** cs.PL, cs.AI, cs.LO
**Utility Score:** 0.86

## Abstract

Language models now write out their reasoning, and people act on it. Yet a right answer can rest on a step that is false, or on one that is true and does not follow from the reason it gives. Checking the answer sees neither, and a prover that finds its own proof of the final claim says nothing about the inference the text made. We treat a reasoning trace as a program: its steps are actions on a reasoning world, and checking the trace is giving that program a semantics. Ore is a small language in which a model rewrites a trace step by step. Every action, right or wrong, has a defined effect on the world and owes two obligations: that its claim follows from the world, and that it follows from the reason the step states. A claim refuted by a checked countermodel is withdrawn, which makes the first error of a trace well defined and keeps the world consistent. A domain is a library written in

## Key Contributions

- Tracepiler/Ore: treat reasoning traces as programs with defined step semantics; checking the trace checks the inference, not just the final answer
- Published 2026-12-03

## Activation

tracepiler, reasoning, traces, as, programs, a, language, utility-0.86
