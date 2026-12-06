---
name: llmdp-u-compiling-llm-reasoning-into-persistent-time-se
description: "LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors"
tags: [cs.LG, cs.AI, stat.ML]
source: arxiv
arxiv_id: 2612.05082
utility: 0.86
published: 2026-12-03
---

# LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors

**Authors:** Ziqi Zhu, Guanghui Wang, Zhihao Lin, Hao Huang...
**Published:** 2026-12-03
**arXiv:** [2612.05082](https://arxiv.org/abs/2612.05082)
**Categories:** cs.LG, cs.AI, stat.ML
**Utility Score:** 0.86

## Abstract

Large language models (LLMs) can adapt anomaly detection to heterogeneous time series, but recent LLM-based detectors keep the model in the scoring loop, coupling score production to repeated context construction and model inference. We introduce LLMDP-U, which uses an LLM as a detector compiler: from a statistical profile of a reference prefix and a numerical interface, it generates and validates a series-specific Python program that emits multiple continuous anomaly scores. The retained program then executes without further LLM calls, and a fixed label-free rank fusion produces the final score. Evaluated offline and transductively on TSB-AD-U Eval-350, Opus-compiled programs achieve 0.5498 Average VUS-PR, a +0.0500 gain over a no-LLM Canonical Program and the third-highest result on the leaderboard. Performance increases from Haiku to Sonnet to Opus under a shared protocol, while a mat

## Key Contributions

- LLMDP-U: LLM compiles reasoning into a persistent series-specific detector program; scoring runs with zero further LLM calls
- Published 2026-12-03

## Activation

llmdp, u, compiling, llm, reasoning, into, persistent, time, se, utility-0.86
