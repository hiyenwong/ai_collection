---
name: stagegate-rsi-stage-decoupled-attribution-and-statistic
description: "StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery"
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.06134
utility: 0.88
published: 2026-12-03
---

# StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery

**Authors:** 
**Published:** 2026-12-03
**arXiv:** [2612.06134](https://arxiv.org/abs/2612.06134)
**Categories:** cs.AI
**Utility Score:** 0.88

## Abstract

Autonomous vulnerability discovery agents powered by large language models (LLMs) hold promise for auditing production codebases, yet enabling them to recursively self-improve (RSI) from their own execution trajectories faces three obstacles: (i) historical benchmark contamination that leaks ground-truth labels or inverts pre/post-fix polarity; (ii) a post-fix specificity collapse, where end-to-end agents achieve high pre-fix recall (74.84%-76.96%) but near-random post-fix specificity (39.22%-43.12%); and (iii) high-variance stochastic optimization, where a 14%-15% per-sample trajectory flip rate causes naive reflective evolution to overfit validation noise or trade recall for specificity. We introduce StageGate-RSI, a framework for evaluating and recursively self-improving such agents. First, we construct two zero-leakage paired benchmarks (PairVuln-Multi, 203 commit pairs; PairVuln-Single, 1,241 commit pairs) via a five-stage automated curation pipeline. Second, we decouple Stage-1 hypothesis generation from Stage-2 agentic verification using Teacher-Forced Hypothesis Cards. Third, we design a seven-slot RSI outer loop featuring four-quadrant contrastive pair reflection and a pre-registered multi-gate statistical defense protocol. Stage-decoupled attribution reveals that 56.9% of end-to-end post-fix false positives on PairVuln-Single stem from Stage-1 post-fix topic shift; pre-fix hypothesis forcing lifts post-fix specificity by 32.36 percentage points to 75.48% and paired 

## Key Contributions

- StageGate-RSI: stage-decoupled attribution + statistically gated reflection fixes contamination and post-fix specificity collapse (39-43%) in self-improving vulnerability agents
- Published 2026-12-03

## Activation

stagegate, rsi, stage, decoupled, attribution, and, statistic, utility-0.88
