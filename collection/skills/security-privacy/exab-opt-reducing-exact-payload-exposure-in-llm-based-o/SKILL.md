---
name: exab-opt-reducing-exact-payload-exposure-in-llm-based-o
description: "ExAb-OPT: Reducing Exact-Payload Exposure in LLM-Based Optimization through Executable Abstraction"
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.05290
utility: 0.85
published: 2026-12-03
---

# ExAb-OPT: Reducing Exact-Payload Exposure in LLM-Based Optimization through Executable Abstraction

**Authors:** Zezhen Ding, Tianlong Chen, Jiheng Zhang
**Published:** 2026-12-03
**arXiv:** [2612.05290](https://arxiv.org/abs/2612.05290)
**Categories:** cs.AI
**Utility Score:** 0.85

## Abstract

Automating the translation of operational requirements into executable optimization programs can reduce the expert effort required to deploy decision models across supply chains, production, and resource allocation. Frontier LLMs provide strong formulation and code-generation capability, but self-hosting them can impose substantial serving and maintenance costs, while sending raw problems to hosted services exposes exact costs, capacities, demands, and entity names. We introduce ExAb-OPT, a model-adaptation-free inference-time framework that splits these responsibilities. A locally deployable model performs the narrower task of factoring numeric and entity payloads into modality-distinct symbolic references while keeping their concrete mappings local. An external frontier LLM writes solver code over the abstracted representation, and the client binds the required numeric values only duri

## Key Contributions

- ExAb-OPT: executable abstraction lets a local model formulate optimization problems while a hosted LLM only sees the abstraction, hiding exact costs/demands
- Published 2026-12-03

## Activation

exab, opt, reducing, exact, payload, exposure, in, llm, based, o, utility-0.85
