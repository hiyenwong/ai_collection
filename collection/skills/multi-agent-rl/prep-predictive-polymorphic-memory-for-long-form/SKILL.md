---
name: prep-predictive-polymorphic-memory-for-long-form
description: "PREP: Predictive Polymorphic Memory for Long-form ..."
tags: [cs.CV, cs.AI, cs.LG]
source: arxiv
arxiv_id: 2611.37686v1
utility: 0.92
published: 2026-11-27
---

# PREP: Predictive Polymorphic Memory for Long-form Egocentric Videos

**Authors:** Lorenzo Venturoli, Nikola Popovic, Alessio Tonioni, Yongqin Xian, Luc Van Gool...
**Published:** 2026-11-27
**arXiv:** [2611.37686v1](https://arxiv.org/abs/2611.37686v1)
**Categories:** cs.CV, cs.AI, cs.LG
**Utility Score:** 0.92

## Abstract

Long-form memory is crucial for egocentric video understanding and its applications in augmented reality and robotics, since questions often hinge on what happened, who was involved, when, and where, minutes or hours earlier. However, existing memory methods are too specialized. Episodic methods lose visual and spatial detail, while spatial methods ignore events and time. None holistically outperforms a general-purpose vision-language model (VLM), and most cannot process streaming video or require hundreds of megabytes per hour. We propose PREP, a streaming memory framework with two branches. The polymorphic branch organizes memory as an evolving tree of concepts, from one-time events to abstract routines. The predictive branch poses challenges about incoming frames, answers them from memory, and forwards the results to the polymorphic branch, which incorporates missing information or reinforces existing knowledge. Built entirely from training-free VLM agents, PREP achieves state-of-the-art results on five episodic and spatial egocentric benchmarks, runs on streaming video in real time, and uses under 1MB/hour of storage. Our analysis shows that PREP retrieves correct evidence more often than competing methods, while nodes summarizing recurring patterns improve accuracy and efficiency. Project page: http://prep.insait.ai.

## Key Contributions

- Novel research in cs.CV, cs.AI
- Published 2026-11-27

## Activation

prep, predictive, polymorphic, memory, longform, egocentric, videos
