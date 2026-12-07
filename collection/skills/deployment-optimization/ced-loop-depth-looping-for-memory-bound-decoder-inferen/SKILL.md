---
name: ced-loop-depth-looping-for-memory-bound-decoder-inferen
description: "CED-Loop: Depth Looping for Memory-Bound Decoder Inference"
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.07005v1
utility: 0.86
published: 2026-12-04
---

# CED-Loop: Depth Looping for Memory-Bound Decoder Inference

**Authors:** Xinyu Nan, Zinan Wang, He Huang, Zhiyuan Lin...
**Published:** 2026-12-04
**arXiv:** [2612.07005v1](https://arxiv.org/abs/2612.07005v1)
**Categories:** cs.AI
**Utility Score:** 0.86

## Abstract

Long-context agentic inference increasingly relies on prefill-decode (PD) disaggregation to separate compute-bound prefill from memory-bound decode. While the Causal Encoder-Decoder (CED) architecture halves prefill computation by splitting the model into an encoder and a decoder that reuses the encoder's global KV cache, it introduces a bandwidth-bound prefill tail where full model weights are read for very few tokens. Conversely, Looped Transformers compress parameter storage by a factor of r via in-place weight reuse without changing logical FLOPs, shrinking the resident weight footprint and easing memory-movement bottlenecks. Together, looping and CED naturally complement each other to boost overall serving throughput. To overcome this memory-movement bottleneck, we propose CED-Loop, a hybrid architecture that trades decoder parameters for recurrent iterations. Specifically, CED-Loop

## Key Contributions

- CED-Loop: looped-transformer weight reuse kills the bandwidth-bound prefill tail of causal encoder-decoder PD disaggregation for long-context agentic inference
- Published 2026-12-04

## Activation

ced, loop, depth, looping, for, memory, bound, decoder, inferen, utility-0.86
