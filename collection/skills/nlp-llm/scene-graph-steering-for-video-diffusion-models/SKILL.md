---
name: scene-graph-steering-for-video-diffusion-models
description: "Scene-Graph Steering for Video Diffusion Models..."
tags: [cs.CV, cs.AI, cs.LG]
source: arxiv
arxiv_id: 2611.37241v1
utility: 0.87
published: 2026-11-27
---

# Scene-Graph Steering for Video Diffusion Models

**Authors:** Leonardo Stoppani, Donald Shenaj, Davide Bacciu
**Published:** 2026-11-27
**arXiv:** [2611.37241v1](https://arxiv.org/abs/2611.37241v1)
**Categories:** cs.CV, cs.AI, cs.LG
**Utility Score:** 0.87

## Abstract

Text-to-video diffusion models can generate remarkable videos, but still struggle when prompts involve multiple relations between objects, often missing or misplacing some of them. Existing approaches tackle this problem using box-based guidance to enforce the desired relations. However, this requires defining the scene layout in advance, manually or using an LLM, for every prompt. This makes the process impractical when scaling to more complex scenes, as it relies on a fixed layout that does not account for what the generator actually produces. We address these limitations by introducing GraphSteer, a plug-and-play method that uses scene graphs to guide generation towards satisfying multiple relations, without requiring any predefined layout. GraphSteer represents the prompt as a scene graph, whose nodes are objects and whose edges describe their spatial relations. We design a Graph Scorer Module that scores every edge directly from cross-attention, so all relations are optimized through a single joint loss. We also observe that existing text-to-video benchmarks are not designed to evaluate multiple relations jointly, making it difficult to identify individual relation failures or assess whether all relations hold in the same video. To address this, we introduce multi-relation prompts and a global preference score based on pairwise VLM judgments. On CogVideoX-5b, GraphSteer improves the T2V-CompBench spatial score from 0.545 to 0.631 and multi-relation per-edge accuracy from

## Key Contributions

- Novel research in cs.CV, cs.AI
- Published 2026-11-27

## Activation

scenegraph, steering, video, diffusion, models
