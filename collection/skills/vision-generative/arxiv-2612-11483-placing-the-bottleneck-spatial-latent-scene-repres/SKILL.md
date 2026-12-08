---
name: arxiv-2612-11483-placing-the-bottleneck-spatial-latent-scene-repres
description: 'Placing the Bottleneck: Spatial Latent Scene Representations for World Models (arXiv: 2612.11483)'
metadata:
  {
    "arxiv_id": "2612.11483",
    "utility": 0.89,
    "title": "Placing the Bottleneck: Spatial Latent Scene Representations for World Models",
    "authors": "Maciej Lewandowski, Michael Pearce, Tsun-Yi Yang, Thomas J. Cashman",
    "url": "https://arxiv.org/abs/2612.11483v1",
    "category": "vision-generative",
    "published": "2026-12-07"
  }
---

# Placing the Bottleneck: Spatial Latent Scene Representations for World Models

**arXiv ID:** 2612.11483
**Authors:** Maciej Lewandowski, Michael Pearce, Tsun-Yi Yang, Thomas J. Cashman
**URL:** https://arxiv.org/abs/2612.11483v1
**Utility Score:** 0.89
**Category:** vision-generative
**Published:** 2026-12-07

## Summary

Spatial latent scene representations preserving geometric structure across viewpoints for world models.

Abstract: Reliable models of the physical world must preserve geometric structure as they predict scenes across viewpoints. In novel view synthesis, highway architectures preserve observation-derived features and their camera provenance, achieving strong reconstruction quality at the cost of decoder-visible context that grows with the number of observations. Fixed bottlenecks compress observations into a bounded, reusable scene memory, often at the cost of reconstruction quality. We investigate how much of this gap arises from limited capacity and how much from losing the geometric relation between memory and renderer. In a scaled-down SVSM architecture, a fixed bottleneck still trails the highway by 1.5 dB even with the same number of tokens. We propose a spatially placed bottleneck variant of SceneTok that assigns each latent slot to a 3D region. A shared, parameter-free relation between patch-c

## Key Takeaways

- Spatial latent scene representations preserving geometric structure across viewpoints for world models.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch vision generative.

## References

- arXiv: https://arxiv.org/abs/2612.11483v1
