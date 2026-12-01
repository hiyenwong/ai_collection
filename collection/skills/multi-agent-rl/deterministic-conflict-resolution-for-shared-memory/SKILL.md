---
name: deterministic-conflict-resolution-for-shared-memory
description: "Deterministic Conflict Resolution for Shared Memor..."
tags: [cs.AI]
source: arxiv
arxiv_id: 2611.41382v1
utility: 0.95
published: 2026-11-30
---

# Deterministic Conflict Resolution for Shared Memory in Multi-Agent LLM Systems

**Authors:** Maryem Jlassi, Hadi Hasan, Ali Chehab
**Published:** 2026-11-30
**arXiv:** [2611.41382v1](https://arxiv.org/abs/2611.41382v1)
**Categories:** cs.AI
**Utility Score:** 0.95

## Abstract

Multi-agent language model systems increasingly rely on shared, persistent memory to coordinate specialized agents, yet existing memory mechanisms provide limited support for resolving contradictory writes in a deterministic, auditable manner. Conventional approaches such as last-write-wins, summarization, and model-based judging may overwrite valid information, depend on non-deterministic decisions, or allow repeated unsupported claims to gain legitimacy. This paper presents the Conflict Resolution Tracer (CRT), a deterministic, zero-LLM middleware for conflict resolution and concurrency control in shared agent memory. CRT enforces a fixed write pipeline comprising provenance validation, oscillation detection, per-path locking, evidence-based arbitration, and immutable lineage tracking. Conflicting claims are scored deterministically from recency, middleware-verified evidence confidence, and domain-specific historical trust, with agent-reported confidence excluded from arbitration. When competing claims are insufficiently distinguishable, CRT abstains and preserves both alternatives rather than forcing an arbitrary decision. We evaluate CRT on three heterogeneous benchmarks spanning real-world rumor verification, multi-provider question answering, and synthetic multi-agent memory. Compared with last-write-wins, CRT improves selective accuracy on every track, significantly so only on the synthetic MSM benchmark, and lowers the incorrect-overwrite rate by 67.8% on QACC and 45.

## Key Contributions

- Novel research in cs.AI
- Published 2026-11-30

## Activation

deterministic, conflict, resolution, shared, memory, multiagent, systems
