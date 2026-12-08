---
name: arxiv-2612-10995-one-model-every-size-training-free-compression-wit
description: 'One Model, Every Size: Training-Free Compression with Weight Tiles as Random Points (arXiv: 2612.10995)'
metadata:
  {
    "arxiv_id": "2612.10995",
    "utility": 0.86,
    "title": "One Model, Every Size: Training-Free Compression with Weight Tiles as Random Points",
    "authors": "Haoyi Yang, Simon Kohaut, Devendra Singh Dhami, Kristian Kersting",
    "url": "https://arxiv.org/abs/2612.10995v1",
    "category": "deployment-optimization",
    "published": "2026-12-07"
  }
---

# One Model, Every Size: Training-Free Compression with Weight Tiles as Random Points

**arXiv ID:** 2612.10995
**Authors:** Haoyi Yang, Simon Kohaut, Devendra Singh Dhami, Kristian Kersting
**URL:** https://arxiv.org/abs/2612.10995v1
**Utility Score:** 0.86
**Category:** deployment-optimization
**Published:** 2026-12-07

## Summary

TileWeaver: training-free compression to a continuum of model sizes via weight tiles as random points.

Abstract: Foundation models are released in only a few sizes per family, while deployment budgets vary continuously. We show that a single pretrained model can be compressed without any training to a continuum of sizes whose quality tracks the natively trained models of its family. TileWeaver cuts every linear layer into small weight tiles, keeps the most important ones and replaces each remaining tile with a pointer to its nearest neighbour in a large pool of candidates. The method rests on one observation: trained weight tiles behave like independent Gaussian points, so the replacement error depends only on the number of candidates. A sufficiently large pool of candidate tiles therefore makes every replacement cheap, and the fraction of kept tiles sets the model size continuously. The pool can be the kept tiles themselves or be generated from a seed; the generated pool is at least as good in per

## Key Takeaways

- TileWeaver: training-free compression to a continuum of model sizes via weight tiles as random points.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch deployment optimization.

## References

- arXiv: https://arxiv.org/abs/2612.10995v1
