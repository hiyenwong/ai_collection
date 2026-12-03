---
name: medinstructbench-vision-audio-language-benchmark-towards-procedural-step
description: "MedInstructBench: Vision-Audio-Language Benchmark ..."
tags: [cs.CV, cs.CL, cs.LG]
source: arxiv
arxiv_id: 2612.03656v1
utility: 0.97
published: 2026-12-02
---

# MedInstructBench: Vision-Audio-Language Benchmark Towards Procedural Step Segmentation and Captioning in Medical Instructional Videos

**Authors:** Zihao Chen, Frédéric Li, Falco Lentzsch, Miho Ohsaki, Marcin Grzegorzek...
**Published:** 2026-12-02
**arXiv:** [2612.03656v1](https://arxiv.org/abs/2612.03656v1)
**Categories:** cs.CV, cs.CL, cs.LG, cs.MM
**Utility Score:** 0.97

## Abstract

Medical instructional videos are one of the main ways to learn health-related procedures. Yet, understanding them requires more than recognizing what is shown: a procedure unfolds as a sequence of steps that may be demonstrated on screen, spoken in narration, or shown as on-screen text, each at a precise moment in time. Existing medical video benchmarks focus on answer localization or vision-only captioning, and lack both a precise, modality-aware definition of a procedural step and training data at scale. To bridge this gap, we present MedInstructBench, a vision-audio-language benchmark for dense procedural video captioning. We define an explicit omni-modal step protocol, covering atomic instructions, a step's onset at its first appearance in any modality, and strict temporal continuity. Under this protocol, we build a test set of 1,974 question-clip pairs from 737 videos through a human-anchored pipeline, in which up to three human annotations per clip are fused with automatic boundary signals by an LLM, checked by an LLM judge and verified by human annotators. We further build a training corpus of 10.4K question-clip pairs, named MedInstruct10K. To provide a robust evaluation for our benchmark, we define a comprehensive framework with evaluation metrics measuring temporal grounding, annotation granularity and captioning quality of the models. We evaluate baseline models based on the Qwen2.5-Omni family, leveraging our corpus for supervised fine-tuning followed by GRPO with

## Key Contributions

- Novel research in cs.CV, cs.CL
- Published 2026-12-02

## Activation

medinstructbench, visionaudiolanguage, benchmark, towards, procedural, step, segmentation, captioning, medical, instructional
