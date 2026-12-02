---
name: kuafu-credit-reward-penalty-decoupling-and-turn-level
description: "KuaFu-Credit: Reward-Penalty Decoupling and Turn-Level Differencing for Credit A"
tags: [arxiv, multi-agent-rl]
source: arxiv
arxiv_id: 2612.01942
utility: 0.88
published: 2026-12-02
---

# KuaFu-Credit: Reward-Penalty Decoupling and Turn-Level Differencing for Credit Assignment in Long-Horizon RL with Lifelong User Memory

**Authors:** Lin Zhu, Jiahao Hui, Junxiu Chen, Xining Ran, Qiujia Ji, Yishen Hu, Siyuan Zhang, Jingdong Shu, Zetai Jiang, Yiyi Chen, Tian Tian, Yeshou Cai, Gong Ch
**Published:** 2026-12-02
**arXiv:** [2612.01942](https://arxiv.org/abs/2612.01942)
**Utility Score:** 0.88
**Category:** multi-agent-rl

## Abstract

Advertising, recommendation, and commercial agents require reusable user understanding, yet implicit user behavior is noisy and fragmented. Lifelong user memory distills this behavior into traceable facts and incrementally aggregates them into structured memory objects. This is a long-horizon, multi-turn decision-making task. Conventional GRPO assigns a shared trajectory-level reward, obscuring individual turns' contributions, carrying over scores from inherited memory, and entangling quality with penalties. We propose KuaFu-Credit, a reward-penalty-decoupled framework for turn-level credit assignment through differencing. Each turn's advantage combines a trajectory-level baseline with separately normalized quality and penalty differences. Counterfactual differencing re-evaluates the previous turn's memory objects using the current turn's input, holding the evaluation input fixed to reduce contamination from inherited memory and noise from changing inputs. A penalty-weight curriculum counteracts collapse to empty memory output, while span credit further refines advantages at the memory-object level. Experiments on an SFT-tuned Qwen3.

## Key Points

- KuaFu-Credit: reward-penalty decoupling + turn-level differencing for long-horizon RL credit assignment

## Activation

kuafu, credit, reward, penalty, decoupling, and, turn, level, 2612.01942
