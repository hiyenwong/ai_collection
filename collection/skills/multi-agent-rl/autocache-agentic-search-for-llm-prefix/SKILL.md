---
name: autocache-agentic-search-for-llm-prefix
description: "AutoCache: Agentic Search for LLM Prefix Cache Com..."
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.03651v1
utility: 0.92
published: 2026-12-02
---

# AutoCache: Agentic Search for LLM Prefix Cache Compression

**Authors:** Chi-Chih Chang, Chien-Yu Lin, Yahya Emara, Ziang Song, Zihao Lin...
**Published:** 2026-12-02
**arXiv:** [2612.03651v1](https://arxiv.org/abs/2612.03651v1)
**Categories:** cs.AI
**Utility Score:** 0.92

## Abstract

Storing and reusing computed states allows LLM serving systems to avoid redundant prefill computation for shared prefixes, reducing time to first token. As context lengths and the number of reusable prefixes grow, however, limited cache capacity forces evictions and expensive recomputation, making storage efficiency critical. This challenge is further complicated by modern hybrid architectures that maintain recurrent and sliding-window states in addition to KV caches, requiring compression strategies that account for model architecture, workload characteristics, and reconstruction cost. We present AutoCache, an agent-driven framework that automatically discovers compression and reconstruction programs for prefix caches. Given a model, dataset, and accuracy target, AutoCache explores a large combinatorial space of compression techniques to compose effective cache-compression recipes, refine existing methods, and discover data- and model-architecture-specific compression opportunities. On the RULER benchmark with 32K context, AutoCache achieves 291.1x KV-cache compression on Qwen3.5-9B, compared with 16.0x for the strongest evaluated baseline. It does so by composing factorization, quantization, entropy coding, and protection of high-saliency cache entries in ways that would be difficult to design manually. More importantly, AutoCache can seamlessly extend compression beyond KV caches to recurrent states in hybrid models. By discovering and exploiting a previously unexploited l

## Key Contributions

- Novel research in cs.AI
- Published 2026-12-02

## Activation

autocache, agentic, search, prefix, cache, compression
