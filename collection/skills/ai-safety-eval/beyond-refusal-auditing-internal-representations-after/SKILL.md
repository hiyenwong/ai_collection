---
name: beyond-refusal-auditing-internal-representations-after
description: "Beyond Refusal: Auditing Internal Representations After Safety Fine-Tuning in Romanized Hindi"
tags: [cs.CL, cs.AI]
source: arxiv
arxiv_id: 2612.05012
utility: 0.85
published: 2026-12-03
---

# Beyond Refusal: Auditing Internal Representations After Safety Fine-Tuning in Romanized Hindi

**Authors:** Trizal Garg, Aarya Jain, Namah Gupta, Aditya Sharan
**Published:** 2026-12-03
**arXiv:** [2612.05012](https://arxiv.org/abs/2612.05012)
**Categories:** cs.CL, cs.AI
**Utility Score:** 0.85

## Abstract

Safety fine-tuning teaches language models to refuse harmful requests, but a model that refuses may still be internally willing to comply. Studies look for this hidden willingness by training simple classifiers (probes) on a model's internal states, but rarely check whether a probe detects willingness or the request itself. We test whether such measurements survive basic controls in English and Romanized Hindi (Hindi in Latin script). We build three checkpoints of Qwen3-8B (the original, one fine-tuned to comply with harmful requests, and one safety fine-tuned to refuse them) and read them with probes and an independent activation oracle. Both probe results fail their controls: a probe separating versions fires just as strongly on harmless requests, and a probe predicting a model's decisions works almost as well using another model's internal states (AUC 0.918 vs. 0.916 in English, simil

## Key Contributions

- Probes on safety-fine-tuned Qwen3-8B may detect the request rather than hidden willingness; basic controls change conclusions about internal compliance after safety FT
- Published 2026-12-03

## Activation

beyond, refusal, auditing, internal, representations, after, utility-0.85
