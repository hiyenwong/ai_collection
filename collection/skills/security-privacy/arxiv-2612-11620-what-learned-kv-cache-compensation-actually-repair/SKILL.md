---
name: arxiv-2612-11620-what-learned-kv-cache-compensation-actually-repair
description: 'What Learned KV-Cache Compensation Actually Repairs (arXiv: 2612.11620)'
metadata:
  {
    "arxiv_id": "2612.11620",
    "utility": 0.85,
    "title": "What Learned KV-Cache Compensation Actually Repairs",
    "authors": "Satyam Rai",
    "url": "https://arxiv.org/abs/2612.11620v1",
    "category": "security-privacy",
    "published": "2026-12-07"
  }
---

# What Learned KV-Cache Compensation Actually Repairs

**arXiv ID:** 2612.11620
**Authors:** Satyam Rai
**URL:** https://arxiv.org/abs/2612.11620v1
**Utility Score:** 0.85
**Category:** security-privacy
**Published:** 2026-12-07

## Summary

What learned KV-cache compensation actually repairs in compressed transformers.

Abstract: Methods that compress the key-value (KV) cache of a pretrained Transformer keep some past tokens and discard the rest, and many add a compact compensation for the discarded tokens, such as their mean key and value. Training-free compensations help little, and the learned ones we designed help only if all compressed layers are calibrated together against the full model's predictions; fitted layer by layer, they give no gain. We ask what such a calibration repairs. Our compensation, CalKV, corrects the discarded tokens' mean key and value with two small networks. Given another document's statistics instead of its own, it keeps 82-92% of its gain, and an adapter of the same size that sees no statistics matches it on both models we tested. What joint calibration repairs is therefore mostly a systematic shift that does not depend on the discarded content, which explains why a recurrent state 

## Key Takeaways

- What learned KV-cache compensation actually repairs in compressed transformers.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch security privacy.

## References

- arXiv: https://arxiv.org/abs/2612.11620v1
