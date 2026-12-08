---
name: arxiv-2612-10927-when-momentum-becomes-stale-avoidable-forgetting-i
description: 'When Momentum Becomes Stale: Avoidable Forgetting in Muon at Language Model Data Switches (arXiv: 2612.10927)'
metadata:
  {
    "arxiv_id": "2612.10927",
    "utility": 0.87,
    "title": "When Momentum Becomes Stale: Avoidable Forgetting in Muon at Language Model Data Switches",
    "authors": "Yanxi Xu, Geng-Ming Jiang",
    "url": "https://arxiv.org/abs/2612.10927v1",
    "category": "general-ml",
    "published": "2026-12-07"
  }
---

# When Momentum Becomes Stale: Avoidable Forgetting in Muon at Language Model Data Switches

**arXiv ID:** 2612.10927
**Authors:** Yanxi Xu, Geng-Ming Jiang
**URL:** https://arxiv.org/abs/2612.10927v1
**Utility Score:** 0.87
**Category:** general-ml
**Published:** 2026-12-07

## Summary

Muon stale momentum: stale-momentum forgetting at language-model data switches; geometric decay but long-lasting effect.

Abstract: Staged pretraining changes the data mixture at known boundaries, but the optimizer's momentum still summarizes the previous mixture. We study what this stale momentum does under Muon when a data source is removed. Its share of the update input decays geometrically, but its effect on the update lasts far longer: ten updates after a web-to-Python switch at width 2048 the stale part is about a third of the input yet changes the update by about the update's full norm, whereas under normalization alone its effect would stay at its input share. In our main configuration Muon also forgets the removed web text more than AdamW at equal progress on code. We trace the persistence to Muon's orthogonalization: finite Newton-Schulz iteration saturates the response to strong stale directions, so the stale contribution stays long while the stale input shrinks, and a proposition for orthogonal blocks mak

## Key Takeaways

- Muon stale momentum: stale-momentum forgetting at language-model data switches; geometric decay but long-lasting effect.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch general ml.

## References

- arXiv: https://arxiv.org/abs/2612.10927v1
