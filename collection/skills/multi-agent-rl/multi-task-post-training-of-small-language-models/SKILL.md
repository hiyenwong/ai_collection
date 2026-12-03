---
name: multi-task-post-training-of-small-language-models
description: "Multi-Task Post-Training of Small Language Models ..."
tags: [cs.CL, cs.IR, cs.LG]
source: arxiv
arxiv_id: 2612.04106v1
utility: 0.87
published: 2026-12-02
---

# Multi-Task Post-Training of Small Language Models for Industrial Job-Person Matching: From SFT Cold-Start to Reinforcement Learning

**Authors:** Fuyuan Zhang, Xiaodong Zhong, Huabi Liang, Ping Lu, Guirong Xu...
**Published:** 2026-12-02
**arXiv:** [2612.04106v1](https://arxiv.org/abs/2612.04106v1)
**Categories:** cs.CL, cs.IR, cs.LG
**Utility Score:** 0.87

## Abstract

Job-person matching is a core component of recruitment platforms. Large language models (LLMs) judge semantics better, yet deploying them here is difficult: online pipelines bound latency and concurrency, API and self-hosted inference costs scale with volume, and long chain-of-thought (CoT) tightens both. We study two scenarios and a low-cost path: resume screening must return a verdict in one minute, replacing a per-call external API with a self-hosted model; ad-invitation ranking must consume all JD-resume pairs in about ten minutes, so any slowdown misses the window. They leave one feasible region: a single small model with no-CoT inference. We build on Qwen3-4B and organize JD dimension extraction, dimension-level matching, and overall matching into a capability ladder, with independent samples and one distillation pipeline for two-stage training: an SFT cold start followed by GSPO-based reinforcement learning (RL). On stratified evaluation sets (4,388/3,587/4,093), SFT (E9) raises the exact-match rate of both structured tasks from 23.0/14.2 to 72.4/59.8, and RL4 further to 88.4/64.1; overall matching stays near 0.64. Dimension extraction exceeds Qwen3.7-Max and DeepSeek-V4-Pro, dimension-level matching trails them by 3.6-7.8 pp yet beats Qwen3.7-Plus and DeepSeek-V4-Flash, and overall matching trades wins and losses with all four. RL gains shrink with reward verifiability: largest on extraction; on noisy semantic judgment, SFT must come first, with RL as conditional refi

## Key Contributions

- Novel research in cs.CL, cs.IR
- Published 2026-12-02

## Activation

multitask, posttraining, small, language, models, industrial, jobperson, matching, coldstart, reinforcement
