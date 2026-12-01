---
name: codingdino-learning-to-represent-what-we
description: "CodingDINO: Learning to Represent What We See as C..."
tags: [cs.CV, cs.LG]
source: arxiv
arxiv_id: 2611.40817v1
utility: 0.9
published: 2026-11-30
---

# CodingDINO: Learning to Represent What We See as Code with Agentic Reinforcement Learning

**Authors:** Qize Yu, Hanzhen Zhang, Yue Chen, Jiarui Lu, Tianxing Chen...
**Published:** 2026-11-30
**arXiv:** [2611.40817v1](https://arxiv.org/abs/2611.40817v1)
**Categories:** cs.CV, cs.LG
**Utility Score:** 0.9

## Abstract

Representations matter. Frontier LLMs increasingly solve complex tasks by writing and executing code, raising the question of how visual inputs can be represented in the same medium. Reconstructing images and videos as executable programs makes appearance, geometry, and temporal dynamics explicit, yielding compositional representations that LLMs can directly inspect, reason over, and edit. Existing vision-to-code methods largely emphasize single-pass generation or inference-time refinement, leaving a gap between using visual feedback and learning from it. We introduce CodingDINO, a unified agentic reinforcement learning (RL) framework for learning internal visual representations through code-based reconstruction. Inspired by DINO, our approach uses observation-to-render consistency as a general learning principle across 2D and 3D images and videos. A unified harness executes and renders SVG, HTML, Three.js, Blender, and animation programs, returning visual renders alongside execution diagnostics. Starting from supervised fine-tuning on verified teacher trajectories, multi-turn RL trains the agent to write, render, inspect, and revise code in this harness. Each trajectory is rewarded by execution validity and visual consistency with the target, measured using frozen DINO features and relative depth. Across six image-to-code and video-to-code benchmarks, CodingDINO rivals frontier LLMs such as Opus 5.5 and GPT-6 Astra, ranking first on 10 of 12 headline metrics and in the top t

## Key Contributions

- Novel research in cs.CV, cs.LG
- Published 2026-11-30

## Activation

codingdino, learning, represent, what, code, agentic, reinforcement, learning
