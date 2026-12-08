---
name: arxiv-2612-10955-crossreplay-prefix-caching-across-hybrid-language
description: 'CrossReplay: Prefix Caching Across Hybrid Language Models (arXiv: 2612.10955)'
metadata:
  {
    "arxiv_id": "2612.10955",
    "utility": 0.89,
    "title": "CrossReplay: Prefix Caching Across Hybrid Language Models",
    "authors": "Zimo Zhang, Yirui Liu, Zhan Qin, Jiawei Shao, Kui Ren...",
    "url": "https://arxiv.org/abs/2612.10955v1",
    "category": "deployment-optimization",
    "published": "2026-12-07"
  }
---

# CrossReplay: Prefix Caching Across Hybrid Language Models

**arXiv ID:** 2612.10955
**Authors:** Zimo Zhang, Yirui Liu, Zhan Qin, Jiawei Shao, Kui Ren...
**URL:** https://arxiv.org/abs/2612.10955v1
**Utility Score:** 0.89
**Category:** deployment-optimization
**Published:** 2026-12-07

## Summary

CrossReplay: prefix caching across hybrid language models; cross-model state transfer avoids re-prefill.

Abstract: In multi-agent workflows, transferring internal states during cross-model communication can spare the receiving model from repeating prefill over context already processed by the sender. For hybrid models, however, existing transfer methods require recurrent states that may be unavailable at intermediate prefix boundaries. We present CrossReplay, to our knowledge the first framework for cross-model prefix caching in hybrid models that reconstructs the recurrent cache on demand at matched prefix boundaries without stored checkpoints. CrossReplay exploits heterogeneity in model computational cost and task accuracy by jointly designing what to transfer and where to reconstruct. Source Replay replays sparse hidden anchors on the source model, then transfers and maps the resulting recurrent cache state. Target Replay transfers the selected anchors, maps them into the target model's hidden spa

## Key Takeaways

- CrossReplay: prefix caching across hybrid language models; cross-model state transfer avoids re-prefill.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch deployment optimization.

## References

- arXiv: https://arxiv.org/abs/2612.10955v1
