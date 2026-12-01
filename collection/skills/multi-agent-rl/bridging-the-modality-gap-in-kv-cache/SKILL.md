---
name: bridging-the-modality-gap-in-kv-cache
description: "Bridging the Modality Gap in KV-Cache Communicatio..."
tags: [cs.AI]
source: arxiv
arxiv_id: 2611.40679v1
utility: 0.88
published: 2026-11-30
---

# Bridging the Modality Gap in KV-Cache Communication via Visually Conditioned Planning

**Authors:** Tiancheng Li, Qingyong Li, Minze Chen, ZhiCheng Yan, Yang Liu...
**Published:** 2026-11-30
**arXiv:** [2611.40679v1](https://arxiv.org/abs/2611.40679v1)
**Categories:** cs.AI
**Utility Score:** 0.88

## Abstract

Inter-agent communication has become a key factor for the efficiency of growing multi-agent systems. KV-cache communication has recently emerged as a promising alternative, as it avoids the computational overhead of repeated prefill and enables layer-wise information propagation. However, we find that KV-cache communication severely degrades cross-modal performance in the VLM-to-LLM regime. We trace this failure to a persistent visual-language distribution gap in the transferred caches. This gap manifests as cross-modal attention decay, where the receiver under-attends to sender-provided visual states due to a mismatch between receiver queries and sender keys. Guided by this insight, we propose Conditioned-on Visual Language Cache Relay (Civil-Relay). Civil-Relay elicits a brief planning phase under visual context to encode additional information into the KV cache, which a lightweight projector then maps into the receiver's decoding prefix. Across five multimodal benchmarks and two model scales, Civil-Relay consistently outperforms existing methods, improving average accuracy by 7.21 and 4.82 points over naive KV-cache projection at 4B and 8B, respectively.

## Key Contributions

- Novel research in cs.AI
- Published 2026-11-30

## Activation

bridging, modality, kvcache, communication, visually, conditioned, planning
