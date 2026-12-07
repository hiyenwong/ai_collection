---
name: learned-behavior-as-ambient-authority-confining-cross-c
description: "Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents"
tags: [cs.CR, cs.AI, cs.CL, cs.LG]
source: arxiv
arxiv_id: 2612.07857v1
utility: 0.9
published: 2026-12-04
---

# Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents

**Authors:** Faouzi El Yagoubi, Alejandro Quintero, Ranwa Al Mallah
**Published:** 2026-12-04
**arXiv:** [2612.07857v1](https://arxiv.org/abs/2612.07857v1)
**Categories:** cs.CR, cs.AI, cs.CL, cs.LG
**Utility Score:** 0.9

## Abstract

Self-evolving LLM agents write procedures and memory notes from their own interactions and reuse them on later requests. Nothing restricts a lesson learned while serving one authorization context to that context, so learned behavior acts as ambient authority. We measured what this costs when nobody attacks the agent. Feedback rewarded task completion and nothing else, no data was poisoned, and yet agents that learned came to release more policy-denied data to requesters whose authorization context they had never learned from. On six open models from 7B to 32B parameters, six generations of learning multiplied these releases by 1.7 to 3.2, and 59% to 79% of the final increase was already there after the first consolidation into memory notes. We trace the increase to the missing scope. Each learned artifact can be bound to the policy key of the episode it came from (authenticated role, dec

## Key Contributions

- Learned behavior is ambient authority: self-evolving agents leak policy-denied data across authorization contexts with no attacker present - context-binding needed for skill/memory writes
- Published 2026-12-04

## Activation

learned, behavior, as, ambient, authority, confining, cross, c, utility-0.9
