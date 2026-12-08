---
name: arxiv-2612-10857-proximal-actor-critic
description: 'Proximal Actor-Critic (arXiv: 2612.10857)'
metadata:
  {
    "arxiv_id": "2612.10857",
    "utility": 0.93,
    "title": "Proximal Actor-Critic",
    "authors": "Zikang Shan, Han Zhong, Xiaoyu Chen, Hangxing Wei, Li Zhao...",
    "url": "https://arxiv.org/abs/2612.10857v1",
    "category": "multi-agent-rl",
    "published": "2026-12-07"
  }
---

# Proximal Actor-Critic

**arXiv ID:** 2612.10857
**Authors:** Zikang Shan, Han Zhong, Xiaoyu Chen, Hangxing Wei, Li Zhao...
**URL:** https://arxiv.org/abs/2612.10857v1
**Utility Score:** 0.93
**Category:** multi-agent-rl
**Published:** 2026-12-07

## Summary

Proximal Actor-Critic: revisiting critic/value modeling for long-horizon multi-turn LLM tool-use RL.

Abstract: Credit assignment drives sample efficiency in reinforcement learning (RL), especially as large language model (LLM) RL shifts toward long-horizon, multi-turn tool use. Although actor-critic methods address credit assignment via a learned value model, critics are largely abandoned in LLM RL because they are difficult to train reliably and rarely justify their cost. We revisit value modeling and identify two root causes of critic failure: a) squared-error regression conflicts with cross-entropy pretraining, failing to leverage pretrained representations, and b) under proximal policy updates, small value drift is buried in large return variance, corrupting the critic online. To address both, we propose Proximal Actor-Critic (PAC), which pairs a pretraining-aligned binary cross-entropy objective with proximal online critic regularization. This regularization reduces in closed form to value-s

## Key Takeaways

- Proximal Actor-Critic: revisiting critic/value modeling for long-horizon multi-turn LLM tool-use RL.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch multi agent rl.

## References

- arXiv: https://arxiv.org/abs/2612.10857v1
