---
name: pass-critic-a-phase-semantic-critic-with-online-to-offl
description: "Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies"
tags: [cs.CV, cs.AI, cs.LG, cs.RO]
source: arxiv
arxiv_id: 2612.05317
utility: 0.86
published: 2026-12-03
---

# Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies

**Authors:** Jianheng Hu, Yunpeng Zhang, Dongfang Xu, Dalong Du...
**Published:** 2026-12-03
**arXiv:** [2612.05317](https://arxiv.org/abs/2612.05317)
**Categories:** cs.CV, cs.AI, cs.LG, cs.RO
**Utility Score:** 0.86

## Abstract

Vision-Language-Action (VLA) policies usually execute whatever a single decode proposes, so one out-of-phase action chunk can sink a long-horizon episode. Test-time selection over sampled candidate chunks offers a promising way to address this issue. However, most existing selectors compress every judgment into a single scalar score, making it difficult to determine whether a candidate should be delayed, skipped, or resampled. Moreover, judgments are discarded after use, so the same mistake may recur at the same stage in subsequent episodes. To overcome these limitations, we propose a closed-loop control framework that integrates semantic verification with experience reuse for more reliable and adaptive policy execution. Specifically, we propose a Phase-semantic Critic (Pass-Critic), which grounds each candidate chunk in the inferred task progress and classifies it into one of four state

## Key Contributions

- Pass-Critic: phase-semantic critic with online-to-offline memory returns delay/skip/resample decisions for VLA action chunks so the same stage mistake is not repeated across episodes
- Published 2026-12-03

## Activation

pass, critic, a, phase, semantic, critic, with, online, to, offl, utility-0.86
