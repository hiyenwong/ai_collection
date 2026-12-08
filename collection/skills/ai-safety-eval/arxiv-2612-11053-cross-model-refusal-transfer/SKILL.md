---
name: arxiv-2612-11053-cross-model-refusal-transfer
description: 'Cross-model Refusal Transfer (arXiv: 2612.11053)'
metadata:
  {
    "arxiv_id": "2612.11053",
    "utility": 0.9,
    "title": "Cross-model Refusal Transfer",
    "authors": "Anthony Nguyen, Wenjun Lin, Yan Yan",
    "url": "https://arxiv.org/abs/2612.11053v1",
    "category": "ai-safety-eval",
    "published": "2026-12-07"
  }
---

# Cross-model Refusal Transfer

**arXiv ID:** 2612.11053
**Authors:** Anthony Nguyen, Wenjun Lin, Yan Yan
**URL:** https://arxiv.org/abs/2612.11053v1
**Utility Score:** 0.90
**Category:** ai-safety-eval
**Published:** 2026-12-07

## Summary

Cross-model refusal transfer: gradient-free refusal alignment transfer across architecture families via orthogonal maps.

Abstract: Safety alignment in large language models normally requires post-training repeated from scratch for every new model family. We introduce Cross-model Refusal Transfer (CRT), a gradient-free method that transfers refusal behavior from an aligned donor LLM into an unaligned recipient from a different architecture family. CRT learns an orthogonal map between model spaces to transport and purify the donor's refusal direction, then permanently writes it into recipient MLP weights via closed-form conditional editing. Across four cross-family pairs spanning four model families, CRT reaches up to an 85.3% Safe Rate on held-out harmful benchmarks while preserving general capabilities and low over-refusal.

## Key Takeaways

- Cross-model refusal transfer: gradient-free refusal alignment transfer across architecture families via orthogonal maps.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch ai safety eval.

## References

- arXiv: https://arxiv.org/abs/2612.11053v1
