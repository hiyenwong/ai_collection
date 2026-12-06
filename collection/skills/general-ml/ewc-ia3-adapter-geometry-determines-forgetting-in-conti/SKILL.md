---
name: ewc-ia3-adapter-geometry-determines-forgetting-in-conti
description: "EWC-IA3: Adapter Geometry Determines Forgetting in Continual Parameter-Efficient Fine-Tuning"
tags: [cs.LG, cs.AI, cs.CV]
source: arxiv
arxiv_id: 2612.04849
utility: 0.88
published: 2026-12-03
---

# EWC-IA3: Adapter Geometry Determines Forgetting in Continual Parameter-Efficient Fine-Tuning

**Authors:** Xiaoyan Li, Lanpei Li, Massimo Coppola, Vincenzo Lomonaco...
**Published:** 2026-12-03
**arXiv:** [2612.04849](https://arxiv.org/abs/2612.04849)
**Categories:** cs.LG, cs.AI, cs.CV
**Utility Score:** 0.88

## Abstract

Continual PEFT methods often treat forgetting as a standalone problem, adding mechanisms to isolate task updates while largely overlooking adapter parameterization. We find that pretrained models naturally exhibit a diagonal-dominant activation-space Fisher, which should reduce cross-task interference. Unfortunately, we show that LoRA induces interference through the cross-factor coupling of its parameterization. Instead, the diagonal-dominant Fisher structure of the pretrained model is preserved by IA$^3$, maintaining the favorable geometry of pretrained features. When IA$^3$ is trained sequentially, it does not introduce additional cross-task interference, even without an explicit interference-control mechanism. On the 100-task ImageNet-R stream, IA$^3$ adapted sequentially (Seq-IA$^3$) reaches 65.21% accuracy, close to the strongest continual learning baseline at 66.62%. Furthermore, 

## Key Contributions

- Adapter geometry determines forgetting: LoRA's cross-factor coupling breaks the pretrained diagonal-dominant Fisher; IA3 preserves it - continual forgetting is a parameterization property
- Published 2026-12-03

## Activation

ewc, ia3, adapter, geometry, determines, forgetting, in, conti, utility-0.88
