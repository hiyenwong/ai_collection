---
name: arxiv-2612-11502-correcting-adamw-momentum-with-feed-forward-output
description: 'Correcting AdamW Momentum with Feed-Forward Output Displacements (arXiv: 2612.11502)'
metadata:
  {
    "arxiv_id": "2612.11502",
    "utility": 0.85,
    "title": "Correcting AdamW Momentum with Feed-Forward Output Displacements",
    "authors": "Yuehu Gong",
    "url": "https://arxiv.org/abs/2612.11502v1",
    "category": "general-ml",
    "published": "2026-12-07"
  }
---

# Correcting AdamW Momentum with Feed-Forward Output Displacements

**arXiv ID:** 2612.11502
**Authors:** Yuehu Gong
**URL:** https://arxiv.org/abs/2612.11502v1
**Utility Score:** 0.85
**Category:** general-ml
**Published:** 2026-12-07

## Summary

Correcting AdamW momentum with feed-forward output displacements: both FFN projections corrected.

Abstract: An AdamW step changes both projections of a feed-forward network (FFN). We evaluate how their accumulated momentum would change the FFN output, then correct both first moments against a local target from the output gradient. We tested the method on dense GELU language models trained on FineWeb-Edu for 28,800 steps and 118M prediction targets. After tuning the optimizers on validation data, we compared frozen settings on new training seeds and test documents. At 97.8M parameters, test perplexity was 47.518 for AdamW, 46.864 for per-matrix activation-keyed momentum (AK) in the FFNs, and 46.207 for our correction. The paired 95% interval favored the correction over AdamW and included zero against AK. At 9.0M, the correction and AK reached 69.453 and 69.560, respectively, versus 70.658 for AdamW. Controls at smaller widths also matched or improved on the joint correction when the partner's t

## Key Takeaways

- Correcting AdamW momentum with feed-forward output displacements: both FFN projections corrected.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch general ml.

## References

- arXiv: https://arxiv.org/abs/2612.11502v1
