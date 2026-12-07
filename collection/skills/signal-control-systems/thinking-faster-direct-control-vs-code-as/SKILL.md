---
name: thinking-faster-direct-control-vs-code-as
description: "Thinking Faster: Direct Control vs Code as Policy vs PPO in Fast Dynamics"
tags: [cs.RO, cs.LG]
source: arxiv
arxiv_id: 2612.06920v1
utility: 0.87
published: 2026-12-04
---

# Thinking Faster: Direct Control vs Code as Policy vs PPO in Fast Dynamics

**Authors:** Sam Padilla
**Published:** 2026-12-04
**arXiv:** [2612.06920v1](https://arxiv.org/abs/2612.06920v1)
**Categories:** cs.RO, cs.LG
**Utility Score:** 0.87

## Abstract

Two reasons are usually given for why large language models do not control machines at the motor command level. The first is speed. A fast machine needs a new command every few tens of milliseconds, and a frontier model takes seconds to minutes to produce one. The other is grounding. The model may not know the dynamics well enough to choose those commands, however long it thinks. We test them separately on bicycle riding, a clear case of fast control that depends on the dynamics. A simulated Unitree G1 humanoid rides through a slalom in three setups, from an e-bike it is bolted to, to a bike it sits on freely and has to pedal. In the first arm, direct control, frontier models choose joint targets at every step, while we freeze the simulation between steps to give them unlimited time to think. With time frozen, Claude Opus 5.5 finished 5 of 9 first-attempt rides, while Claude Fable 5.2 an

## Key Contributions

- Bicycle-riding humanoid decouples speed vs grounding: PPO beats code-as-policy and direct LLM control in fast dynamics - grounding, not just latency, limits LLM motor control
- Published 2026-12-04

## Activation

thinking, faster, direct, control, vs, code, as, utility-0.87
