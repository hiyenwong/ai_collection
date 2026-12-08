---
name: arxiv-2612-11013-nxdirection-bringing-the-nx-bit-to-the-residual-st
description: 'NXDirection: Bringing the NX-bit to the Residual Stream (arXiv: 2612.11013)'
metadata:
  {
    "arxiv_id": "2612.11013",
    "utility": 0.93,
    "title": "NXDirection: Bringing the NX-bit to the Residual Stream",
    "authors": "Tamás Vörös",
    "url": "https://arxiv.org/abs/2612.11013v1",
    "category": "ai-safety-eval",
    "published": "2026-12-07"
  }
---

# NXDirection: Bringing the NX-bit to the Residual Stream

**arXiv ID:** 2612.11013
**Authors:** Tamás Vörös
**URL:** https://arxiv.org/abs/2612.11013v1
**Utility Score:** 0.93
**Category:** ai-safety-eval
**Published:** 2026-12-07

## Summary

NXDirection: NX-bit for the residual stream; untrusted-token forward-surface intervention blocks indirect prompt injection.

Abstract: Indirect prompt injection attacks exploit the absence of any enforced boundary between instructions and data in the shared token stream of a language model. We show that such a boundary is nevertheless encoded as a linear direction in the residual stream, recoverable by per-token difference-in-means on hidden states. Intervening on externally-sourced (untrusted) tokens at inference time, via forward-pass hooks at a small number of layers, yields a training-free defense against indirect prompt injection, which we call NXDirection by analogy to the NX-bit in operating-system memory. The defense relies only on token provenance to identify external-data spans, and assumes no knowledge of whether or where an injection appears within them; all external-data tokens are untrusted by construction. The projection along this direction is removed from every such token -- gated to fire only on tokens

## Key Takeaways

- NXDirection: NX-bit for the residual stream; untrusted-token forward-surface intervention blocks indirect prompt injection.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch ai safety eval.

## References

- arXiv: https://arxiv.org/abs/2612.11013v1
