---
name: arxiv-2612-11421-mgraph-a-multi-level-graph-based-system-for-observ
description: 'MGraph: A Multi-Level Graph-Based System for Observing, Diagnosing, and Simulating Large-Scale LLM Training (arXiv: 2612.11421)'
metadata:
  {
    "arxiv_id": "2612.11421",
    "utility": 0.88,
    "title": "MGraph: A Multi-Level Graph-Based System for Observing, Diagnosing, and Simulating Large-Scale LLM Training",
    "authors": "Yulong Ao, Qingliang Zhang, Weitao Li, Ke Yang, Yufeng Yang...",
    "url": "https://arxiv.org/abs/2612.11421v1",
    "category": "deployment-optimization",
    "published": "2026-12-07"
  }
---

# MGraph: A Multi-Level Graph-Based System for Observing, Diagnosing, and Simulating Large-Scale LLM Training

**arXiv ID:** 2612.11421
**Authors:** Yulong Ao, Qingliang Zhang, Weitao Li, Ke Yang, Yufeng Yang...
**URL:** https://arxiv.org/abs/2612.11421v1
**Utility Score:** 0.88
**Category:** deployment-optimization
**Published:** 2026-12-07

## Summary

MGraph: multi-level graph system for observing/diagnosing/simulating large-scale LLM training.

Abstract: In large-scale LLM training, distributed synchronization and concurrent streams obscure what truly limits end-to-end performance: delays propagate across devices, while local speedups often fail to shorten step time. Disconnected workload, framework, and hardware measurements further hide whether slowdowns stem from load skew, execution stalls, or hardware faults. Existing tools sit at two extremes: kernel tracers are too heavy for continuous production use and lack end-to-end dependency context, whereas coarse stage-level models miss fine-grained overlap. We present MGraph, a system unifying lightweight runtime observability with multi-level dependency-graph modeling. Exploiting the static schedule of synchronous training, MGraph compiles job configurations and framework semantics into an all-rank dependency graph (PipelineIR and OperationIR). At runtime, it collects workload metrics, o

## Key Takeaways

- MGraph: multi-level graph system for observing/diagnosing/simulating large-scale LLM training.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch deployment optimization.

## References

- arXiv: https://arxiv.org/abs/2612.11421v1
