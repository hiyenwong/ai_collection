---
name: arxiv-2612-10685-extracting-parameters-from-deep-transformers
description: 'Extracting Parameters from Deep Transformers (arXiv: 2612.10685)'
metadata:
  {
    "arxiv_id": "2612.10685",
    "utility": 0.88,
    "title": "Extracting Parameters from Deep Transformers",
    "authors": "Xiaoen Lin, Ruijie Ma, Jiaming Liu, Yi Chen, Hongbo Yu...",
    "url": "https://arxiv.org/abs/2612.10685v1",
    "category": "ai-safety-eval",
    "published": "2026-12-07"
  }
---

# Extracting Parameters from Deep Transformers

**arXiv ID:** 2612.10685
**Authors:** Xiaoen Lin, Ruijie Ma, Jiaming Liu, Yi Chen, Hongbo Yu...
**URL:** https://arxiv.org/abs/2612.10685v1
**Utility Score:** 0.88
**Category:** ai-safety-eval
**Published:** 2026-12-07

## Summary

Extracting parameters of deep causal transformers from chosen inputs and final residual vectors.

Abstract: We recover the attention and feed-forward projection matrices of a deep causal Transformer, up to the transformations that leave its function unchanged, from chosen post-embedding inputs and final residual vectors. Previous work recovered one block and shallow stacks, the deepest with six layers. We separate attention heads from short sequences by exploiting the low rank of their value-output maps, and identify SwiGLU neurons from the first- or second-order variation of the leading response. The components are then fitted together, and the layer order follows from head-neuron interactions with one unknown per pair, which permits a matrix-free solve. Several steps are nonlinear searches whose success we verify numerically rather than prove. Under the separation conditions stated in the paper, binary64 forward evaluations recovered every projection in every layer and assigned every head an

## Key Takeaways

- Extracting parameters of deep causal transformers from chosen inputs and final residual vectors.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch ai safety eval.

## References

- arXiv: https://arxiv.org/abs/2612.10685v1
