---
name: careharness-a-biopsychosocial-clinical-reasoning-harness
description: "CareHarness: A Biopsychosocial Clinical Reasoning ..."
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.03330v1
utility: 0.88
published: 2026-12-02
---

# CareHarness: A Biopsychosocial Clinical Reasoning Harness for Longitudinal Healthcare Agents

**Authors:** Rui Sheng, Yangliduo Lai, Yanjie Zhang, Wenshuo Zhang, Zixin Chen...
**Published:** 2026-12-02
**arXiv:** [2612.03330v1](https://arxiv.org/abs/2612.03330v1)
**Categories:** cs.AI
**Utility Score:** 0.88

## Abstract

Personal healthcare agents aim to support the same individual across repeated interactions, making the ability to analyze longitudinal health records central to reliable assistance. Although agent harnesses have improved how models use external information and tools in multiple settings, longitudinal healthcare still lacks a dedicated harness for organizing evolving patient data and guiding how an agent uses them over time. We introduce CareHarness with three components: a BPSM-guided patient-data representation, clinician-inspired actions, and a handbook governing their use. We also design an Evidence-Attributed Reward for Reinforcement Learning (EAR-RL) to teach the model how to use this harness. Each evidence-gathering action exposes source-preserving patient-record items, which we call evidence pieces. EAR-RL scores their utility, attributes credit to the actions that acquired them, and constructs an action-level reward. Across all three backbones on MedMemoryBench, the strongest EAR-RL-based CareHarness variant ranks first, outperforming the strongest backbone-matched external baseline by 4.6-6.6 Macro points. Standalone EAR-RL performs best with gemma3-12b-it, while sequential SFT+EAR-RL performs best with Qwen3-8B and Llama-3.1-8B-Instruct.

## Key Contributions

- Novel research in cs.AI
- Published 2026-12-02

## Activation

careharness, biopsychosocial, clinical, reasoning, harness, longitudinal, healthcare, agents
