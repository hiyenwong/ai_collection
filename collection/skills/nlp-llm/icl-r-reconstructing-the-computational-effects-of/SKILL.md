---
name: icl-r-reconstructing-the-computational-effects-of
description: "ICL-R: Reconstructing the Computational Effects of..."
tags: [cs.AI]
source: arxiv
arxiv_id: 2611.37031v1
utility: 0.92
published: 2026-11-27
---

# ICL-R: Reconstructing the Computational Effects of Demonstrations for Implicit Multimodal In-Context Learning

**Authors:** Shi Qiu, Ziwei Yan, Yunkai Dang, Hongguang Zhang, Wenbin Li
**Published:** 2026-11-27
**arXiv:** [2611.37031v1](https://arxiv.org/abs/2611.37031v1)
**Categories:** cs.AI
**Utility Score:** 0.92

## Abstract

Multimodal in-context learning (ICL) enables multimodal large language models (MLLMs) to adapt to downstream tasks through interleaved image and text demonstrations. However, retaining these demonstrations not only increases the sequence length and latency at inference time but also makes predictions sensitive to how demonstrations are selected and presented. Although existing implicit ICL methods approximate demonstration effects through representation shifts or attention routing, they still suffer from coarse or partial reconstruction of these effects. To address these limitations, we first decompose the change in attention output caused by demonstrations into the attention routing shift, the value shift, their interaction, and information contributed directly by demonstration tokens. Based on this decomposition, we propose In-Context Learning via Reconstruction (ICL-R), a lightweight framework for jointly reconstructing these computational effects. Aiming at incomplete reconstruction under demonstration removal, we propose mass-restoring joint attention-value calibration which jointly calibrates attention routing and value representations while rescaling the attention output. To further extend supervision beyond isolated state matching, we introduce a Riemannian state transition objective that aligns both incoming states and the transitions induced by attention. Extensive experiments across multiple MLLMs and benchmarks show that ICL-R improves performance while maintainin

## Key Contributions

- Novel research in cs.AI
- Published 2026-11-27

## Activation

iclr, reconstructing, computational, effects, demonstrations, implicit, multimodal, incontext, learning
