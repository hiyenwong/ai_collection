---
name: abstractions-for-scaling-reinforcement-learning-in
description: "Abstractions for Scaling Reinforcement Learning in..."
tags: [cs.LG]
source: arxiv
arxiv_id: 2611.41000v1
utility: 0.88
published: 2026-11-30
---

# Abstractions for Scaling Reinforcement Learning in JAX

**Authors:** Noah Farr
**Published:** 2026-11-30
**arXiv:** [2611.41000v1](https://arxiv.org/abs/2611.41000v1)
**Categories:** cs.LG
**Utility Score:** 0.88

## Abstract

Reinforcement learning (RL) is no longer confined to games and simulated control but has become central to the post-training of large language and vision-language-action models. We present boonta, a distributed RL library in JAX that unifies these settings under one set of abstractions, which keep the techniques for scaling out of algorithms and environments. Its training loops, networks and data sources provide multi-GPU training, asynchronous collection, reduced precision and custom kernels, so the same algorithm implementation runs from CartPole to the post-training of a language model. PPO on Craftax-Classic scales across the GPUs of a node, the recurrent behavior cloning implementation pretrains GPT-2, and recurrent GRPO post-trains Qwen3 to play a number-guessing game through tool calls, all without changing the algorithms. With the same settings, boonta matches the throughput of Stoix on most benchmarks, and its scaling techniques make it faster with large batches. The code is released under the Apache 2.0 license at https://github.com/noahfarr/boonta.

## Key Contributions

- Novel research in cs.LG
- Published 2026-11-30

## Activation

abstractions, scaling, reinforcement, learning
