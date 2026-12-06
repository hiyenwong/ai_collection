---
name: longmemos-zero-llm-write-deterministic-long-term-memory
description: "LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents"
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.04831
utility: 0.85
published: 2026-12-03
---

# LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents

**Authors:** Yi Wang
**Published:** 2026-12-03
**arXiv:** [2612.04831](https://arxiv.org/abs/2612.04831)
**Categories:** cs.AI
**Utility Score:** 0.85

## Abstract

Long-horizon enterprise AI agents must preserve evolving facts, implicit preferences, and policy revisions across extended multi-session histories. Existing agent memory pipelines often invoke LLMs and dense embeddings at write time to extract facts or rewrite summaries, adding per-turn inference costs, endpoint coupling, and provenance loss. We present LongMemOS, a single-executable Rust deterministic memory operating system with a zero-LLM, zero-learned-embedding write path. Incoming turns are persisted offline in an encrypted, append-only local store split at 32 KiB UTF-8 boundaries, with server-assigned monotonic sequence numbers, SHA-256 verification, and an embedded lightweight graph index. Conflict tracking and multi-path retrieval are decoupled from writes via explicit supersedes chains and optional asynchronous consolidation. Using one frozen binary (SHA-256: 6fe5dc92...), we ev

## Key Contributions

- LongMemOS: zero-LLM zero-embedding deterministic write path for enterprise agent memory; encrypted append-only Rust store, no per-turn inference cost
- Published 2026-12-03

## Activation

longmemos, zero, llm, write, deterministic, long, term, memory, utility-0.85
