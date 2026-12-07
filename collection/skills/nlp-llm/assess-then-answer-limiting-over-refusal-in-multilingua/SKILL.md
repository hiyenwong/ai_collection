---
name: assess-then-answer-limiting-over-refusal-in-multilingua
description: "Assess, Then Answer: Limiting Over-Refusal in Multilingual Safety Self-Distillation"
tags: [cs.AI, cs.CL]
source: arxiv
arxiv_id: 2612.07023v1
utility: 0.85
published: 2026-12-04
---

# Assess, Then Answer: Limiting Over-Refusal in Multilingual Safety Self-Distillation

**Authors:** Maxim Iziumov, Rinat Mullakhmetov, Valentin Malykh, Ivan Titov
**Published:** 2026-12-04
**arXiv:** [2612.07023v1](https://arxiv.org/abs/2612.07023v1)
**Categories:** cs.AI, cs.CL
**Utility Score:** 0.85

## Abstract

Despite substantial progress in safety alignment, the safety behaviour of language models remains strongly language-dependent. Given the scarcity of safety supervision in many languages, we study how to transfer safety behaviour from English while limiting over-refusal. In our main experiments, standard multilingual self-distillation reduces harmful compliance but increases refusals of benign requests. We introduce Assess-Then-Answer (ATA), which separates safety assessment from response generation. A frozen model assesses each request with access to its English translation and produces guidance on whether to answer and what a safe response can include. The same model uses this guidance to score student-generated responses during distillation. The student receives only the target-language request. Across four evaluation languages, ATA reduces full refusals of benign requests relative to 

## Key Contributions

- Assess-Then-Answer separates safety assessment from generation in multilingual self-distillation, cutting over-refusal while keeping harmful-compliance gains
- Published 2026-12-04

## Activation

assess, then, answer, limiting, over, refusal, in, multilingua, utility-0.85
