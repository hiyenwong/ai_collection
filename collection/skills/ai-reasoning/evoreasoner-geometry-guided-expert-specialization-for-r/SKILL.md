---
name: evoreasoner-geometry-guided-expert-specialization-for-r
description: "EvoReasoner: Geometry Guided Expert Specialization for Recursive Reasoning"
tags: [cs.LG]
source: arxiv
arxiv_id: 2612.04990
utility: 0.85
published: 2026-12-03
---

# EvoReasoner: Geometry Guided Expert Specialization for Recursive Reasoning

**Authors:** Haowen Chen, Han Li, Junyu Zhong, Guozhang Chen
**Published:** 2026-12-03
**arXiv:** [2612.04990](https://arxiv.org/abs/2612.04990)
**Categories:** cs.LG
**Utility Score:** 0.85

## Abstract

Recursive reasoning models extend computation by repeatedly applying shared parameters, yet a single shared transition function must serve solved inputs and unresolved hard instances alike. Adapting parameters to those unresolved instances while preserving fast early inference requires a common signal that both selects a specialist's training population and triggers that specialist on new inputs. We introduce EvoReasoner, a geometry guided expert cascade that uses recurrent classification token (CLS) representations as this shared operational interface. At an intermediate recurrent checkpoint, principal component analysis and binary K means partition CLS states into two clusters, which training correctness labels identify as success enriched and failure enriched regions. Each successor expert inherits its parent's parameters, doubles the maximum recurrent step budget, and fine tunes on t

## Key Contributions

- EvoReasoner: recurrent CLS geometry selects and triggers expert specialists at intermediate checkpoints of recursive reasoning models
- Published 2026-12-03

## Activation

evoreasoner, geometry, guided, expert, specialization, for, r, utility-0.85
