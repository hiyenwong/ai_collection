---
name: rlef-reinforcement-learning-from-ecosystem-feedback
description: "RLEF: Reinforcement Learning from Ecosystem Feedba..."
tags: [cs.CL, cs.LG]
source: arxiv
arxiv_id: 2612.03359v1
utility: 0.95
published: 2026-12-02
---

# RLEF: Reinforcement Learning from Ecosystem Feedback for LLM-Powered Industrial Retrieval

**Authors:** Ziwei Guan, Shivani Modi, Buyun Zhang, Liang Luo, Zhengyu Zhang...
**Published:** 2026-12-02
**arXiv:** [2612.03359v1](https://arxiv.org/abs/2612.03359v1)
**Categories:** cs.CL, cs.LG
**Utility Score:** 0.95

## Abstract

Industrial recommendation systems increasingly use LLM-generated content as input, but the generators are still trained primarily with language-level objectives that ignore the retrieval outcomes their content induces. Attributed conversions appear to provide the missing supervision, but each conversion reflects a specific interaction. The resulting signal is sparse and does not generalize across the broader candidate set. We propose Reinforcement Learning from Ecosystem Feedback (RLEF), which combines attributed conversions with qualified off-loop engagement and turns them into a rank-based reward over the serving candidate index. For mobile app advertising on a major platform, we post-train an LLM generator with on-policy rollouts scored by the frozen production encoder and serving-time candidate index, rewarding profiles that rank feedback targets ahead of hard-negative competitors. Across five independent offline runs, RLEF improves recall@200 by 10.6% over a strong reward-filtered distillation baseline. Reward-source controls show that ecosystem feedback supplies most of the gain, while evaluations with nine dense encoders show transfer beyond the training embedding space. We deployed in two stages. A first launch introduced the semantic-profile path with a zero-shot generator and lifted the App Ads topline metric by 2.1% and conversion rate by 1.0%. A follow-up launch of the RLEF-trained generator, with an updated candidate ordering, added a further 2.79% and 0.8%, resp

## Key Contributions

- Novel research in cs.CL, cs.LG
- Published 2026-12-02

## Activation

rlef, reinforcement, learning, ecosystem, feedback, llmpowered, industrial, retrieval
