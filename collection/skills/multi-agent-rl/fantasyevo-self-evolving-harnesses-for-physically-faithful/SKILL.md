---
name: fantasyevo-self-evolving-harnesses-for-physically-faithful
description: "FantasyEvo: Self-Evolving Harnesses for Physically..."
tags: [cs.CV, cs.AI]
source: arxiv
arxiv_id: 2611.37090v1
utility: 0.87
published: 2026-11-27
---

# FantasyEvo: Self-Evolving Harnesses for Physically Faithful Video Generation

**Authors:** Mingju Gao, Zhaoxu Sun, Fan Jiang, Ziyu Zhu, Mengchao Wang...
**Published:** 2026-11-27
**arXiv:** [2611.37090v1](https://arxiv.org/abs/2611.37090v1)
**Categories:** cs.CV, cs.AI
**Utility Score:** 0.87

## Abstract

Video diffusion models (VDMs) generate visually convincing footage but routinely violate physical laws. Pairing them with reasoning agents that rewrite the prompt seems a natural fix, but existing physics-aware agents gain little: across three VDMs and two benchmarks, the best of them exceeds a hand-written rewriting template by at most 4.6 points and falls below it in three of six settings. We argue that what is missing is not more test-time reasoning but better communication with the VDM: the same agent produces markedly different videos depending on how it writes the prompt, and what works for one VDM need not work for another. Therefore, we propose FantasyEvo, which learns a model-specific communication policy through iterative self-improvement: a judge agent scores generated videos against physical criteria, an evolution agent revises the policy based on which criteria failed and how the prompt conveyed them, and only revisions that improve held-out performance are kept. At test time, the frozen policy adds a single prompt-writing step per task, with one VDM call and no feedback loop. On Physics-IQ and StEvo across three VDMs, FantasyEvo outperforms raw prompting by 8.5 and 24.7 points on average, surpassing prior agent-based methods by 3.4 and 13.3 points.

## Key Contributions

- Novel research in cs.CV, cs.AI
- Published 2026-11-27

## Activation

fantasyevo, selfevolving, harnesses, physically, faithful, video, generation
