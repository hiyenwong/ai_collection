---
name: when-action-history-overrides-vision-understanding-and
description: "When Action History Overrides Vision: Understanding and Mitigating Late-Layer Copying in Multimodal Game Agents"
tags: [cs.CV, cs.AI, cs.CL, cs.LG]
source: arxiv
arxiv_id: 2612.05412
utility: 0.88
published: 2026-12-03
---

# When Action History Overrides Vision: Understanding and Mitigating Late-Layer Copying in Multimodal Game Agents

**Authors:** Zhecheng Hu, Yuanyi Xu, Siyu Li, Zhixu Li...
**Published:** 2026-12-03
**arXiv:** [2612.05412](https://arxiv.org/abs/2612.05412)
**Categories:** cs.CV, cs.AI, cs.CL, cs.LG
**Utility Score:** 0.88

## Abstract

Vision-language-action (VLA) agents in 3D games condition each step on recent video frames and their own past actions to sustain motion across occlusions. When the scene changes abruptly, however, those past actions can override current vision: in Minecraft, an agent can note that a target vanished and still emit repeated attack commands. Studying three open VLA backbones from 2B to 9B parameters, we find that late hidden states still linearly encode visual target direction, yet a small set of late Softmax attention heads drives stale-action repetition. On identical camera-turn clips in fine-tuned OpenHA-7B, swapping those heads' outputs from a conflicting history induced 19 of 20 wrong-way turns, while the reverse swap restored all 20 turns. To suppress stale copying without freezing other action channels, we train LoRA adapters on paired histories with counterfactual loss masked to the

## Key Contributions

- Late-layer copying: late softmax attention heads drive stale-action repetition in VLA game agents even while target direction stays linearly decodable; action history overrides vision
- Published 2026-12-03

## Activation

when, action, history, overrides, vision, understanding, and, utility-0.88
