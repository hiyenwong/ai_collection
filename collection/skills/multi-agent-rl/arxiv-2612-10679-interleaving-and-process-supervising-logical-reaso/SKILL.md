---
name: arxiv-2612-10679-interleaving-and-process-supervising-logical-reaso
description: 'Interleaving and Process-Supervising Logical Reasoning with Verifiable Reasoning Structure (arXiv: 2612.10679)'
metadata:
  {
    "arxiv_id": "2612.10679",
    "utility": 0.9,
    "title": "Interleaving and Process-Supervising Logical Reasoning with Verifiable Reasoning Structure",
    "authors": "Zhening Li, Renfei Dang, Shujian Huang",
    "url": "https://arxiv.org/abs/2612.10679v1",
    "category": "multi-agent-rl",
    "published": "2026-12-07"
  }
---

# Interleaving and Process-Supervising Logical Reasoning with Verifiable Reasoning Structure

**arXiv ID:** 2612.10679
**Authors:** Zhening Li, Renfei Dang, Shujian Huang
**URL:** https://arxiv.org/abs/2612.10679v1
**Utility Score:** 0.90
**Category:** multi-agent-rl
**Published:** 2026-12-07

## Summary

VERST: verifiable reasoning structure training; process supervision checks logical validity of intermediate steps.

Abstract: Large language models have demonstrated strong reasoning capabilities through Reinforcement Learning with Verifiable Rewards (RLVR). However, RLVR typically uses outcome correctness as a binary reward and lacks a strict check on the logical validity of intermediate steps, which matters more in logical reasoning. In this paper, we propose VERST (VErifiable Reasoning Structure Training), a training framework that obtains a process supervision signal from a symbolic solver's formal verification. The framework introduces VERS, a verifiable reasoning structure of atomic facts and explicit inferences, which can be easily translated into SMT-LIB format and verified by a symbolic solver. Based on this, our two-stage training applies: In Reasoning Structure Learning stage, the model is trained to generate VERS at each step by supervised fine-tuning. In the Process-supervised RLVR stage, reinforce

## Key Takeaways

- VERST: verifiable reasoning structure training; process supervision checks logical validity of intermediate steps.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch multi agent rl.

## References

- arXiv: https://arxiv.org/abs/2612.10679v1
