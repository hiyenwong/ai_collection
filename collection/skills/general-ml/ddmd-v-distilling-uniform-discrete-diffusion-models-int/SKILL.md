---
name: ddmd-v-distilling-uniform-discrete-diffusion-models-int
description: "DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator"
tags: [cs.LG, cs.CV]
source: arxiv
arxiv_id: 2612.06298
utility: 0.85
published: 2026-12-03
---

# DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator

**Authors:** 
**Published:** 2026-12-03
**arXiv:** [2612.06298](https://arxiv.org/abs/2612.06298)
**Categories:** cs.LG, cs.CV
**Utility Score:** 0.85

## Abstract

Discrete diffusion has emerged as a competitive paradigm for visual generation, yet high-quality generation still relies on repeated refinement steps, limiting its use in low-latency interactive video generation. Compressing this process into a single forward pass is particularly challenging for video, where tens of thousands of categorical variables must jointly establish coherent spatial structure and temporal dynamics without subsequent correction. In this work, we present DDMD-V, to our knowledge the first one-step distillation framework for uniform discrete diffusion video generation. DDMD-V extends on-policy distribution matching to the uniform discrete diffusion setting, using student-induced intermediate states along the teacher's metric-dependent corruption path. To complement token-level distribution matching, we further introduce spatiotemporal adversarial regularization in the FSQ embedding space, providing a learned signal over multi-token spatial and temporal configurations. Distilled from URSA-1.7B, our student Mei generates a 49-frame $320\times512$ video comprising 33,280 discrete tokens in a single network forward pass. It achieves a VBench Total of 82.25 compared with 81.75 for the 50-step teacher, while reducing the number of function evaluations (NFEs) from 100 to one when counting the teacher's conditional and unconditional guidance branches. With BF16 inference, Mei reaches a generation throughput of more than 50 video frames per second on a single H200

## Key Contributions

- DDMD-V: first one-step distillation of uniform discrete diffusion video generation via on-policy distribution matching; single-pass coherent video
- Published 2026-12-03

## Activation

ddmd, v, distilling, uniform, discrete, diffusion, models, int, utility-0.85
