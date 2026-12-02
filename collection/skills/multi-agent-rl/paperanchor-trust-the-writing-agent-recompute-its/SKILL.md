---
name: paperanchor-trust-the-writing-agent-recompute-its
description: "PaperAnchor: Trust the Writing Agent, Recompute Its Numbers"
tags: [arxiv, multi-agent-rl]
source: arxiv
arxiv_id: 2611.39561
utility: 1.0
published: 2026-12-02
---

# PaperAnchor: Trust the Writing Agent, Recompute Its Numbers

**Authors:** Thanh-Huy Nguyen, Ulas Bagci
**Published:** 2026-12-02
**arXiv:** [2611.39561](https://arxiv.org/abs/2611.39561)
**Utility Score:** 1.0
**Category:** multi-agent-rl

## Abstract

Coding agents now write research papers from their repositories and revise them under a large language model (LLM) reviewer, yet nothing in this loop checks that the numbers they type follow from the data. We introduce PaperAnchor, a check that runs at each edit. For every number it writes, the agent also writes a short recipe, a few lines of Python that return the unrounded value from the raw data, and a Claude Code hook reruns it as soon as the number is typed. To find where such a check belongs, we build AnchorBench, a testbed of recent arXiv papers, real repositories, hand-checked numbers, and papers seeded with errors that favor the paper's own method, and we compare five placements of a number check against no check and a placebo. When five numbers are wrong, LLM reviewers quote them in more than nine of ten reviews, yet lower their score by at most about 3 points out of 100. Offered as a tool to our main writer, the check leaves as many planted errors as no check, and how many remain varies by writer.

## Key Points

- PaperAnchor: every number a writing agent emits must carry a Python recipe recomputed from raw data via hook - directly adoptable

## Activation

paperanchor, trust, the, writing, agent, recompute, its, 2611.39561
