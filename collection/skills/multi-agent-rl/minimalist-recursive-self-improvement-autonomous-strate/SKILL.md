---
name: minimalist-recursive-self-improvement-autonomous-strate
description: "Minimalist Recursive Self-Improvement: Autonomous Strategy Evolution and Its Stability Limits"
tags: [cs.LG, cs.AI, cs.CL]
source: arxiv
arxiv_id: 2612.07676v1
utility: 0.89
published: 2026-12-04
---

# Minimalist Recursive Self-Improvement: Autonomous Strategy Evolution and Its Stability Limits

**Authors:** Yuxiang Lu, Dongjie Wang, Yanjie Fu, Yanyong Huang...
**Published:** 2026-12-04
**arXiv:** [2612.07676v1](https://arxiv.org/abs/2612.07676v1)
**Categories:** cs.LG, cs.AI, cs.CL
**Utility Score:** 0.89

## Abstract

Does sustained reasoning improvement require greater complexity in training design, training compute, and inference compute? We study Qwen2.5-Math-1.5B on a fixed, predominantly K12 mathematics corpus. Scaffolded supervised self-training (ScafRSI) improves over 22 generations but slows as entropy contracts sharply. Removing external scaffolds yields MinRSI, which learns directly from the base model via binary answer verification, rank-32 LoRA, and Dr. GRPO, without supervised warm-up, distillation, or learned reward models. Across three seeds, MinRSI matches ScafRSI's mean terminal accuracy in roughly one-tenth of its reported native accelerator-hours and surpasses it after 15 generations in under 30 A100-hours per text-only lineage. Uniform sampling sustains learning. Without length rewards, MinRSI more than doubles internal token efficiency. Under a shared 3,000-token inference budget,

## Key Contributions

- MinRSI: scaffold-free recursive self-improvement (binary verification + LoRA + Dr. GRPO) matches scaffolded self-training over 22 generations; entropy contraction sets the stability limit
- Published 2026-12-04

## Activation

minimalist, recursive, self, improvement, autonomous, strate, utility-0.89
