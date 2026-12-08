---
name: arxiv-2612-11606-short-hops-long-plans-training-free-long-horizon-p
description: 'Short Hops, Long Plans: Training-Free Long-Horizon Planning with JEPA World Models (arXiv: 2612.11606)'
metadata:
  {
    "arxiv_id": "2612.11606",
    "utility": 0.88,
    "title": "Short Hops, Long Plans: Training-Free Long-Horizon Planning with JEPA World Models",
    "authors": "Tal Oved, Lior Wolf",
    "url": "https://arxiv.org/abs/2612.11606v1",
    "category": "vision-generative",
    "published": "2026-12-07"
  }
---

# Short Hops, Long Plans: Training-Free Long-Horizon Planning with JEPA World Models

**arXiv ID:** 2612.11606
**Authors:** Tal Oved, Lior Wolf
**URL:** https://arxiv.org/abs/2612.11606v1
**Utility Score:** 0.88
**Category:** vision-generative
**Published:** 2026-12-07

## Summary

Training-free long-horizon planning with JEPA world models: 92%->17% success collapse diagnosis and fixes.

Abstract: JEPA world models plan well from pixels at the short horizon of their benchmarks. We reproduce Hamiltonian JEPA and find its success on PushT drops from 92% to 31% and 17% (500 test episodes) when the goal is moved from 25 to 50 and 75 environment steps away. The simulator reveals two failures. With the standard short horizon, the planner makes little progress toward a distant goal, even with the true simulator as its model; with a horizon long enough to reach the goal, prediction errors grow quickly and the planner exploits them. In our tests, planning further ahead, searching beyond the default budget and averaging trained models do not help at long horizons. We therefore plan over a graph of offline data and let the world model plan only short hops toward its waypoints. The latent decides which states are linked, but paths cost one per recorded transition and two per neighbour edge: s

## Key Takeaways

- Training-free long-horizon planning with JEPA world models: 92%->17% success collapse diagnosis and fixes.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch vision generative.

## References

- arXiv: https://arxiv.org/abs/2612.11606v1
