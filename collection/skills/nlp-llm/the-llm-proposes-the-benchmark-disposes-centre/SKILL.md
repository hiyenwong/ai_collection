---
name: the-llm-proposes-the-benchmark-disposes-centre
description: "The LLM Proposes, the Benchmark Disposes: Centre Bias in LLM-Driven Automated Algorithm Design"
tags: [cs.NE, cs.AI]
source: arxiv
arxiv_id: 2611.35819
utility: 0.87
published: 2026-11-26
---

# The LLM Proposes, the Benchmark Disposes: Centre Bias in LLM-Driven Automated Algorithm Design

**Authors:** 
**Published:** 2026-11-26
**arXiv:** [2611.35819](https://arxiv.org/abs/2611.35819)
**Categories:** cs.NE, cs.AI
**Utility Score:** 0.87

## Abstract

Large language models (LLMs) are increasingly used to design black-box optimisation algorithms automatically (LLM-driven automated algorithm design, LLM-AAD). Selected by scores on training benchmarks, many of which place optima at or near the search-box centre, do LLM-AAD optimisers develop a centre or origin bias? Using Kůdela's shift-ratio test and the BIAS toolbox, we screen 330 published LLM-generated algorithms from six sources, flagging 1.9% (6/312) at $D=5$ and 1.8% (5/276) at $D=10$. A controlled LLaMEA experiment then varies only the training benchmark: with unshifted functions (optima near the origin), 5/20 final algorithms are flagged at $D=10$ vs. 0/20 with randomly shifted functions (exploratory; Holm-corrected $p=0.094$). On independent test instances, centre-trained algorithms lose more performance when the optimum moves (AOCC gap: median 0.024 vs. 0.005, mean 0.092 vs. 0.005; Mann-Whitney $p=0.003$, $r=0.52$), driven by four losing 0.30-0.36. Across all 497 best-so-far algorithms, biased code reaches the top under both regimes (6/20 vs. 3/20 runs) but persists to the end more often under unshifted training (5/6 vs. 0/3). A single code edit removes the flag for all ten examined biased algorithms, uncovering unreported LLM-optimiser mechanisms including a velocity clamp equal to box half-width (landing particles on the centre) and origin-trapping bugs. For four of five centre-trained algorithms this edit causes no detectable loss on shifted instances, unlike CM

## Key Contributions

- Centre-bias audit of 330 LLM-generated optimizers: unshifted training benchmarks implant origin bias (5/20 flagged vs 0/20 shifted) - benchmark design flaw for LLM-AAD
- Published 2026-11-26

## Activation

the, llm, proposes, the, benchmark, disposes, centre, utility-0.87
