---
name: compare-before-you-pack-single-pass-joint
description: "Compare Before You Pack: Single-Pass Joint Evidenc..."
tags: [cs.CL, cs.AI, cs.IR]
source: arxiv
arxiv_id: 2611.40954v1
utility: 0.88
published: 2026-11-30
---

# Compare Before You Pack: Single-Pass Joint Evidence Selection for Long-Term Conversational Memory

**Authors:** Beichen Huang, Zongxi Li, Haoran Xie
**Published:** 2026-11-30
**arXiv:** [2611.40954v1](https://arxiv.org/abs/2611.40954v1)
**Categories:** cs.CL, cs.AI, cs.IR
**Utility Score:** 0.88

## Abstract

Long-term conversational agents answer queries over hundreds of sessions where few turns support the answer. Verbatim retrieval scores turns individually for topical relevance, missing state updates, multi-turn links, and cross-query calibration, forcing systems to feed noisy, outdated turns inside a fixed top-$k$ window. Most memory systems therefore rely on offline LLM memory construction to resolve conflicts, link sessions, and compact context, burning tens of millions of tokens and irreversibly losing dates or phrasing. To recover these benefits directly over lossless verbatim retrieval, we propose Vernier, a single-pass evidence selector trained over frozen retrieval. Given a query and retrieved candidates, Vernier compares all turns bidirectionally in one forward pass, retains compact evidence sets, and prunes redundant or outdated turns within a budget under one fixed threshold. Evaluated zero-shot across five readers and four benchmarks up to 1.5M tokens, Vernier beats offline builders by $\geq$+7.7 pp on LongMemEval-S with zero LLM builds. It also outperforms full-budget reranking by +2.5-2.8 pp on LongMemEval-S/M using 50%-57% fewer tokens, matching end-to-end latency on LongMemEval-S.

## Key Contributions

- Novel research in cs.CL, cs.AI
- Published 2026-11-30

## Activation

compare, before, pack, singlepass, joint, evidence, selection, longterm, conversational, memory
