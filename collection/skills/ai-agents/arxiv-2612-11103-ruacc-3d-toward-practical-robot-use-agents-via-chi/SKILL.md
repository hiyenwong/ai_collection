---
name: arxiv-2612-11103-ruacc-3d-toward-practical-robot-use-agents-via-chi
description: 'RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Harness Co-Design (arXiv: 2612.11103)'
metadata:
  {
    "arxiv_id": "2612.11103",
    "utility": 0.89,
    "title": "RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Harness Co-Design",
    "authors": "Dongzhan Zhou, Xinchi Zhou, Ming Yang, Gang Wu, Wanli Ouyang...",
    "url": "https://arxiv.org/abs/2612.11103v1",
    "category": "ai-agents",
    "published": "2026-12-07"
  }
---

# RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Harness Co-Design

**arXiv ID:** 2612.11103
**Authors:** Dongzhan Zhou, Xinchi Zhou, Ming Yang, Gang Wu, Wanli Ouyang...
**URL:** https://arxiv.org/abs/2612.11103v1
**Utility Score:** 0.89
**Category:** ai-agents
**Published:** 2026-12-07

## Summary

RUAcc-3D: chip-harness co-design for practical robot-use agents; 80% of episode time is single-stream token decoding.

Abstract: Robot-use agents (RUAs) built on large language models solve diverse manipulation tasks without task-specific training, but remain too slow for practical deployment: a single episode often takes tens of minutes, with roughly 80% of total time spent in single-stream token decoding. Optimizing the agent harness alone cannot deliver deployable speed without dedicated low-latency serving. We therefore co-design both the accelerator and the agent harness around this memory-bandwidth bottleneck. On the chip side, we design RUAcc-3D, a realizable 3D-stacked accelerator placing DRAM directly above 128 cores (64 TB/s), paired with co-designed kernels that sustain over 96% of 3D DRAM bandwidth in decode and up to 67.8% whole-chip Tensor MFU in prefill; in architectural simulation, it decodes one stream at about 3,300 tokens per second across contexts up to 640K tokens and retains 85% of its decode

## Key Takeaways

- RUAcc-3D: chip-harness co-design for practical robot-use agents; 80% of episode time is single-stream token decoding.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch ai agents.

## References

- arXiv: https://arxiv.org/abs/2612.11103v1
