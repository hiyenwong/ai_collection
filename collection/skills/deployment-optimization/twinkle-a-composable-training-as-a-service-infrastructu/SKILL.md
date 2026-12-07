---
name: twinkle-a-composable-training-as-a-service-infrastructu
description: "Twinkle: A Composable Training-as-a-Service Infrastructure for Multi-Tenant Post-Training"
tags: [cs.LG]
source: arxiv
arxiv_id: 2612.07153v1
utility: 0.85
published: 2026-12-04
---

# Twinkle: A Composable Training-as-a-Service Infrastructure for Multi-Tenant Post-Training

**Authors:** Yuze Zhao, Peixiang Tan, Yunlin Mao, Kaiwen Wei...
**Published:** 2026-12-04
**arXiv:** [2612.07153v1](https://arxiv.org/abs/2612.07153v1)
**Categories:** cs.LG
**Utility Score:** 0.85

## Abstract

Post-training workflows such as SFT, DPO, and GRPO differ in control flow as well as in loss, yet existing systems fix this control flow inside trainers, and each parameter-efficient task usually receives its own deployment of the base model. We present Twinkle, a Training-as-a-Service infrastructure for multi-tenant LLM post-training on NVIDIA GPUs and Huawei Ascend NPUs. Twinkle treats training operations rather than training loops as the unit of execution, so each algorithm is a client program over the same operations. It represents each tenant's adapter and training state as a logical resource over a shared, resident base model. Three tenants sharing a 284B-parameter model on 32 NPUs use 65.9% less device memory, with a 4.9% increase in update time, and a client-driven GRPO loop learns on par with veRL. Twinkle is the core training infrastructure at China Merchants Bank and backs a t

## Key Contributions

- Twinkle: operations-as-unit Training-as-a-Service for multi-tenant SFT/DPO/GRPO across NVIDIA and Ascend with logical resource adapters
- Published 2026-12-04

## Activation

twinkle, a, composable, training, as, a, service, infrastructu, utility-0.85
