---
name: correct-but-unsafe-memory--and-thread-safety-violations
description: "Correct but Unsafe: Memory- and Thread-Safety Violations in LLM-Generated CUDA Kernels"
tags: [cs.CR, cs.AI]
source: arxiv
arxiv_id: 2612.06798v1
utility: 0.87
published: 2026-12-04
---

# Correct but Unsafe: Memory- and Thread-Safety Violations in LLM-Generated CUDA Kernels

**Authors:** Mohamed Tarek Ibn Ziad, Bodhisatwa Chatterjee, Siva Kumar Sastry Hari, Rajan Yadav...
**Published:** 2026-12-04
**arXiv:** [2612.06798v1](https://arxiv.org/abs/2612.06798v1)
**Categories:** cs.CR, cs.AI
**Utility Score:** 0.87

## Abstract

LLM-based coding agents now write GPU kernels in minutes. Agentic optimization loops and kernel benchmark leaderboards accept these kernels once they pass a handful of tests. Yet passing those tests says nothing about their memory or thread safety. We present the first large-scale empirical study of this gap, spanning eight frontier and open-weight models, two public benchmarks, a production agentic framework, and agentic optimization loops. We find that about one in seventeen test-passing kernels reads out of bounds, reads uninitialized memory, or has a data race, and nearly half of these return correct outputs even where they violate. Worse, half the violations occur at untested inputs, so a sanitizer run on the tested inputs misses them too. However, checking safety in every round of an optimization loop cuts GPT-6 Sol's unsafe final kernels from 17 to 2 of 157, at a 14% speed cost fo

## Key Contributions

- 1 in 17 test-passing LLM-generated CUDA kernels has memory/thread-safety violations (OOB, uninitialized reads, races); passing kernel benchmarks says nothing about safety
- Published 2026-12-04

## Activation

correct, but, unsafe, memory, , and, thread, safety, violations, utility-0.87
