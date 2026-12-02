---
name: sealkv-accurate-low-bit-kv-compression-for-faster
description: "SealKV: Accurate Low-Bit KV Compression for Faster LLM Inference"
tags: [arxiv, nlp-llm]
source: arxiv
arxiv_id: 2612.02036
utility: 0.88
published: 2026-12-02
---

# SealKV: Accurate Low-Bit KV Compression for Faster LLM Inference

**Authors:** Lijie Yang, Tri Dao, Ravi Netravali, Rajarshi Saha, Muhammed Fatih Balın
**Published:** 2026-12-02
**arXiv:** [2612.02036](https://arxiv.org/abs/2612.02036)
**Utility Score:** 0.88
**Category:** nlp-llm

## Abstract

Long-context reasoning and agentic workloads have made the key-value (KV) cache the dominant cost of LLM serving: it is re-read at every decoding step and grows with every generated token, bounding both decoding speed and concurrency. Compressing it pays off only if it combines high quality, low memory use, and fast serving, yet existing quantization methods sacrifice at least one: they require offline calibration, lose accuracy at low bit widths, or save memory without a measured speedup. We introduce SealKV, the first KV-cache compression method that achieves all three, by bringing trellis-coded quantization to a cache that grows continuously. Our key insight is that quantization can take place in sealed blocks, each coded only once all its tokens have arrived; sealing decouples trellis encoding from the newest token and exposes a subtractable per-channel offset, shared by neighboring tokens, that rotation alone cannot remove; subtracting it also lifts three existing quantizers by up to 32 points on GPT-OSS-120B retrieval. We also observe that a shorter trellis is affordable online at little loss: the code's quality depends far less on its window size than its encoding cost does.

## Key Points

- SealKV: accurate low-bit KV compression without offline calibration for faster LLM serving

## Activation

sealkv, accurate, low, bit, kv, compression, for, faster, 2612.02036
