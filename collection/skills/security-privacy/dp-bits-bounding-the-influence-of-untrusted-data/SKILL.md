---
name: dp-bits-bounding-the-influence-of-untrusted-data
description: "DP-Bits: Bounding the Influence of Untrusted Data on AI Agent Planners with Priced Guidance"
tags: [cs.CR, cs.AI]
source: arxiv
arxiv_id: 2612.05556
utility: 0.87
published: 2026-12-03
---

# DP-Bits: Bounding the Influence of Untrusted Data on AI Agent Planners with Priced Guidance

**Authors:** Nils Lukas, Tameem Bakr
**Published:** 2026-12-03
**arXiv:** [2612.05556](https://arxiv.org/abs/2612.05556)
**Categories:** cs.CR, cs.AI
**Utility Score:** 0.87

## Abstract

Prompt injection can turn AI agents against their users through instructions hidden in untrusted data. Methods for secure-by-design agentic control therefore adopt a pattern where a planner agent is isolated from untrusted data and writes code that an interpreter runs, at the cost of substantially reduced utility. Recent methods recover utility by giving the planner agent limited hints about the data, but without a provable bound on their influence, they cannot rule out adaptive attacks. We propose DP-Bits, which provably bounds the influence of hints by giving each source of untrusted data a budget in bits, measured through a priced guidance protocol. The planner agent asks a reader model multiple-choice questions and predicts each answer, and DP-Bits lets the answer deviate from this prediction only by a bounded factor, charging the source more bits the less the planner expected the an

## Key Contributions

- DP-Bits: priced guidance provably bounds how many bits of untrusted data influence an isolated agent planner, closing the adaptive-attack hole in hint-based secure agent designs
- Published 2026-12-03

## Activation

dp, bits, bounding, the, influence, of, untrusted, data, utility-0.87
