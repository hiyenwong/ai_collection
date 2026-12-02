---
name: videocoevo-co-evolving-diagnostic-policies-and-solver
description: "VideoCoEvo: Co-Evolving Diagnostic Policies and Solver Harnesses for Long-Video "
tags: [arxiv, multi-agent-rl]
source: arxiv
arxiv_id: 2612.01732
utility: 0.86
published: 2026-12-02
---

# VideoCoEvo: Co-Evolving Diagnostic Policies and Solver Harnesses for Long-Video Understanding

**Authors:** Yuelin Zhang, Li Zhao, ShuaiHang Sun, Yihao Sun, Xingyu Qian, Yuanxing Xu, Ruijin Jin, Han Zhu, Wenbing Huang
**Published:** 2026-12-02
**arXiv:** [2612.01732](https://arxiv.org/abs/2612.01732)
**Utility Score:** 0.86
**Category:** multi-agent-rl

## Abstract

Long-video question answering often requires locating relevant events and connecting information across video segments. An agent can make mistakes when searching for, retaining, or interpreting that information. As the execution harness improves, the causes of the remaining errors can change, making fixed diagnostic guidance less effective. We introduce VideoCoEvo, a framework that co-evolves the Solver harness and its diagnostic policy with frozen model weights. The Diagnostic Agent diagnoses individual failures from traces, groups them into issue cards by hypothesized mechanism, and provides guidance for targeted harness revisions. Paired validation measures error repairs, regressions, and inference API cost to select revisions. When harness evolution stalls, this feedback guides diagnostic policy refinement. Candidate policies are compared under matched conditions based on the harness revisions they produce. Across five long-video benchmarks, VideoCoEvo achieves 80.28% mean accuracy, improving over the initial harness, evolution with a fixed diagnostic policy, and direct editing from raw traces by 3.80, 1.30, and 2.05 percentage points, respectively.

## Key Points

- VideoCoEvo: co-evolves solver harness and diagnostic policy for long-video understanding

## Activation

videocoevo, co, evolving, diagnostic, policies, and, solver, 2612.01732
