---
name: fane-function-aligned-neural-engine-for-rule-consistent
description: "FANE: Function-Aligned Neural Engine for Rule-Cons..."
tags: [cs.CV, cs.AI]
source: arxiv
arxiv_id: 2611.37049v1
utility: 0.89
published: 2026-11-27
---

# FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation

**Authors:** Ziyuan Zhao, Yuxuan Wu, Gus Xia
**Published:** 2026-11-27
**arXiv:** [2611.37049v1](https://arxiv.org/abs/2611.37049v1)
**Categories:** cs.CV, cs.AI
**Utility Score:** 0.89

## Abstract

Current video generation models can produce high-quality, game-style videos from text prompts. Game world models build on this by injecting action control into video backbones, turning generative models into interactive game simulators. While such works move toward playable world models, maintaining consistency with underlying game rules remains a key challenge, which is crucial for human gameplay. Recent works typically address this by explicitly modeling rule-based states. However, these methods depend on deterministic logic programmed by humans or LLM agents, or on full-parameter joint fine-tuning, which limits the models' generalizability and flexibility. In this paper, we propose FANE, a hierarchical architecture that aligns a neural state engine with a pretrained video backbone so that the two levels complement each other: the engine provides the rules that the video lacks, and the video provides the geometry of the map that the engine lacks. With the backbone frozen, we train only one lightweight neural state engine and lightweight adaptation modules, achieving rule-consistent game simulation. To test our method, we release DoomState, a benchmark with exact ground truth on both videos and game states from engine simulation. Experiments show that our method maintains strong rule adherence, state accuracy and visual quality on both trained maps and unseen maps compared with other control architectures. Overall, our bi-directionally aligned neural engine architecture is r

## Key Contributions

- Novel research in cs.CV, cs.AI
- Published 2026-11-27

## Activation

fane, functionaligned, neural, engine, ruleconsistent, video, game, simulation
