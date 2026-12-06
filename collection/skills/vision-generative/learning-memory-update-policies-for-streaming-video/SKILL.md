---
name: learning-memory-update-policies-for-streaming-video
description: "Learning Memory Update Policies for Streaming Video Understanding through Reinforcement Learning"
tags: [cs.CV, cs.AI]
source: arxiv
arxiv_id: 2612.04928
utility: 0.85
published: 2026-12-03
---

# Learning Memory Update Policies for Streaming Video Understanding through Reinforcement Learning

**Authors:** Xiaokun Sun, Shida Wang, Zhou Tao, Xiang Chen...
**Published:** 2026-12-03
**arXiv:** [2612.04928](https://arxiv.org/abs/2612.04928)
**Categories:** cs.CV, cs.AI
**Utility Score:** 0.85

## Abstract

Streaming video understanding requires compact memory that preserves useful information as new observations arrive. Existing training-free methods often compress visual memory using heuristic criteria, while conventional KV-cache pruning has limited applicability to the linear-attention layers of hybrid backbones. We propose MURL (Memory Update Reinforcement Learning), a framework that learns visual-token retention policies for recursive memory updates through reinforcement learning. With the vision-language backbone frozen, a lightweight selector scores tokens from retained history and newly arrived observations. A history gate combines current contextual scores with stored importance estimates to guide repeated compression. We train the policy using video-level caption feedback from a frozen backbone. Experiments with Qwen3.5-4B and Qwen3.5-9B on StreamingBench, OVO-Bench and Video-MME

## Key Contributions

- MURL: RL-learned visual-token retention policies for recursive streaming-video memory updates outperform heuristic compression criteria
- Published 2026-12-03

## Activation

learning, memory, update, policies, for, streaming, video, utility-0.85
