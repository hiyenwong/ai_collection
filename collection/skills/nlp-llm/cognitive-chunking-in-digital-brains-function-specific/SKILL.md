---
name: cognitive-chunking-in-digital-brains-function-specific
description: "Cognitive Chunking in Digital Brains? Function-Specific Expert Sets in Mixture o"
tags: [arxiv, nlp-llm]
source: arxiv
arxiv_id: 2612.00738
utility: 0.86
published: 2026-12-02
---

# Cognitive Chunking in Digital Brains? Function-Specific Expert Sets in Mixture of Experts Language Models (Preliminary Report)

**Authors:** Jei Blanchard
**Published:** 2026-12-02
**arXiv:** [2612.00738](https://arxiv.org/abs/2612.00738)
**Utility Score:** 0.86
**Category:** nlp-llm

## Abstract

Mixture of Experts (MoE) language models route tokens to a subset of experts, but it is not yet clear whether routing follows the meaning of the text or what the model does with it. To investigate this, we identified and tested four common functions a model can perform when working on a problem - reading, reasoning, writing, and tool use - across two domains, mathematics (math) and programming (code). We ran Qwen3-30B-A3B on 400 problems under each of the four functions, generating 1,600 traces. We measured expert use by each expert's contribution to layer output, rather than by frequency of selection. We found that function accounted for 48% of the variation in expert use and domain for 37%; experts used for different functions within the same problem overlapped less than chance would predict, and the difference persisted for identical tokens. Our results suggest that expert use is organized by function and stable enough across items to support expert caching mechanisms, which would reduce the memory needed to serve these models outside high-performance data centers.

## Key Points

- Cognitive chunking in MoE LLMs: function-specific expert sets across reading/reasoning/writing/tool use

## Activation

cognitive, chunking, in, digital, brains, function, specific, 2612.00738
