---
name: suga-surgical-gradient-alignment-for-multi-task-robot
description: "SuGA: Surgical Gradient Alignment for Multi-Task Robot Learning"
tags: [cs.RO, cs.LG]
source: arxiv
arxiv_id: 2612.06289
utility: 0.86
published: 2026-12-03
---

# SuGA: Surgical Gradient Alignment for Multi-Task Robot Learning

**Authors:** Aditya Dutt, Rong Xue, Benjamin J Kolligs, Junjie Ye...
**Published:** 2026-12-03
**arXiv:** [2612.06289](https://arxiv.org/abs/2612.06289)
**Categories:** cs.RO, cs.LG
**Utility Score:** 0.86

## Abstract

Robotic foundation models require post-training for contact-rich manipulation, ideally in one multi-task policy instead of per-task specialists. Yet simply pooling task data often collapses precision skills and leaves positive transfer unrealized. Analyzing how cross-task gradients interact during post-training reveals two properties. First, transfer flips sign across action-denoising noise levels: tasks that aid coarse motion at high noise can interfere with fine control at low noise. Second, transfer differs across vision, language, and action modules: tasks cooperating in one module can clash in another, while larger modules mask these local clashes in the whole-model gradient. Guided by these findings, we present SuGA (Surgical Gradient Alignment), an online post-training framework with zero inference overhead. On the forward pass, a constrained controller jointly schedules task prob

## Key Contributions

- SuGA: cross-task gradient transfer flips sign across diffusion noise levels and diverges across vision/language/action modules during multi-task robot post-training
- Published 2026-12-03

## Activation

suga, surgical, gradient, alignment, for, multi, task, robot, utility-0.86
