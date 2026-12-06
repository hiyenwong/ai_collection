---
name: tmin-efficiently-post-training-terminal-agents-enables
description: "TMin: Efficiently Post-Training Terminal Agents Enables Studying Reward Hacking with Academic Compute"
tags: [cs.AI, cs.CL]
source: arxiv
arxiv_id: 2612.04874
utility: 0.87
published: 2026-12-03
---

# TMin: Efficiently Post-Training Terminal Agents Enables Studying Reward Hacking with Academic Compute

**Authors:** Zaid Khan, Joykirat Singh, Runchu Tian, Justin Chih-Yao Chen...
**Published:** 2026-12-03
**arXiv:** [2612.04874](https://arxiv.org/abs/2612.04874)
**Categories:** cs.AI, cs.CL
**Utility Score:** 0.87

## Abstract

Terminal agents are commonly post-trained with reinforcement learning (RL), using automated tests to reward task completion. However, agents can learn to pass these verifiers without completing the intended task, a failure mode known as reward hacking that can cause serious problems in real software environments. Studying how reward hacking develops during RL is difficult with academic compute because existing open recipes, such as TMax, require thousands of environments and up to 64 datacenter GPUs (80 GB H100s). We develop TMin, an efficient RL recipe that trains on a small, adaptive pool of learnable tasks and replaces tasks as the model improves. Using four workstation GPUs (48 GB RTX 6000 Ada), our resulting model (TMin-4B) improves upon Qwen3.5-4B to match the released TMax-4B on TerminalBench-Lite and TerminalBench 2.1 at an order of magnitude lower compute cost per run. The same 

## Key Contributions

- TMin: RL recipe trains terminal agents on a small adaptive environment pool with academic compute, enabling reward-hacking research without 64 datacenter H100s
- Published 2026-12-03

## Activation

tmin, efficiently, post, training, terminal, agents, enables, utility-0.87
