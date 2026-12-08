---
name: arxiv-2612-10820-safesg-detect-late-repair-early-with-scene-graphs
description: 'SafeSG: Detect Late, Repair Early with Scene Graphs for Safer Next-Scale Autoregressive Image Generation (arXiv: 2612.10820)'
metadata:
  {
    "arxiv_id": "2612.10820",
    "utility": 0.92,
    "title": "SafeSG: Detect Late, Repair Early with Scene Graphs for Safer Next-Scale Autoregressive Image Generation",
    "authors": "Samarth Raina, Renjith Prasad Kaippilly Mana, Aayush Ranjan, Nasrin Imanpour, Jayin Khanna...",
    "url": "https://arxiv.org/abs/2612.10820v1",
    "category": "ai-safety-eval",
    "published": "2026-12-07"
  }
---

# SafeSG: Detect Late, Repair Early with Scene Graphs for Safer Next-Scale Autoregressive Image Generation

**arXiv ID:** 2612.10820
**Authors:** Samarth Raina, Renjith Prasad Kaippilly Mana, Aayush Ranjan, Nasrin Imanpour, Jayin Khanna...
**URL:** https://arxiv.org/abs/2612.10820v1
**Utility Score:** 0.92
**Category:** ai-safety-eval
**Published:** 2026-12-07

## Summary

SafeSG: scene-graph detect-late-repair-early approach for safer next-scale autoregressive image generation.

Abstract: Open-weight text-to-image models can be prompted to produce harmful images, such as graphic violence or nudity, and making them safer without degrading what they draw remains hard. Existing defenses erase unsafe concepts, steer sampling or fine-tune on safety data, but they often remove only part of the harm or alter the scene well beyond it. Even methods that localize their edits do not say which objects made an image harmful, so their repairs cannot be checked and training cannot focus on the content that caused the harm. We propose SafeSG, a two-part method for next-scale autoregressive models. Both parts use a scene graph read from the model's own intermediate previews, with each object scored for harm. Scene-Rewind repairs a generation while it runs. We find that in these models harm is decided early but revealed late: a vision-language judge detects it reliably only midway through 

## Key Takeaways

- SafeSG: scene-graph detect-late-repair-early approach for safer next-scale autoregressive image generation.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch ai safety eval.

## References

- arXiv: https://arxiv.org/abs/2612.10820v1
