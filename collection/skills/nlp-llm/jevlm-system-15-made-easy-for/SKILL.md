---
name: jevlm-system-15-made-easy-for
description: "JeVLM: System 1.5 Made Easy for VLMs..."
tags: [cs.CV, cs.AI]
source: arxiv
arxiv_id: 2612.04177v1
utility: 0.89
published: 2026-12-02
---

# JeVLM: System 1.5 Made Easy for VLMs

**Authors:** Shihua Zhang, Haiquan Lu, Xinchao Wang
**Published:** 2026-12-02
**arXiv:** [2612.04177v1](https://arxiv.org/abs/2612.04177v1)
**Categories:** cs.CV, cs.AI
**Utility Score:** 0.89

## Abstract

Recent System 1 models offer fast, intuitive judgments without extended deliberation, while System 2 models rely on autoregressive reasoning in vision-language models (VLMs) to tackle complex problems. Rather than treating these two systems separately, we explore whether a single VLM can leverage its own rapid decisions to steer the reasoning process, combining strong performance and high efficiency within a System 1.5 framework. In this paper, we introduce JeVLM, a simple yet effective paradigm that turns a single frozen VLM into a System 1.5 reasoner by interleaving Pilot mode for fast System 1-style decisions with Jet mode for deliberate System 2-style reasoning and answering, without any additional training or auxiliary models. Specifically, Pilot controls when to think, adaptively initiating or terminating chain-of-thought (CoT) to avoid redundant and potentially misleading thinking. It also determines what to see, limiting the visual evidence initially delivered to Jet and supplying additional observations as needed. Guided by these decisions from Pilot, Jet reasons or directly answers using the available CoT trace and selected visual evidence. In turn, Jet's evolving CoT trace informs Pilot's subsequent decisions, forming a closed-loop System 1.5 process to continuously adapt its own reasoning and visual evidence. Experiments across multiple VLM backbones and visual benchmarks demonstrate that JeVLM rivals both System 2 CoT and recent System 1.5 methods, while offering

## Key Contributions

- Novel research in cs.CV, cs.AI
- Published 2026-12-02

## Activation

jevlm, system, made, easy, vlms
