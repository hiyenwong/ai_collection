---
name: the-harm-audits-cant-see-how-reward-model
description: "The Harm Audits Can't See: How Reward-Model Bias Reaches Users"
tags: [arxiv, ai-safety-eval]
source: arxiv
arxiv_id: 2612.02240
utility: 0.87
published: 2026-12-02
---

# The Harm Audits Can't See: How Reward-Model Bias Reaches Users

**Authors:** Xiaoyang Wang, Tianrui Wang, Christopher C. Yang
**Published:** 2026-12-02
**arXiv:** [2612.02240](https://arxiv.org/abs/2612.02240)
**Utility Score:** 0.87
**Category:** ai-safety-eval

## Abstract

Reward models decide which answers language-model users receive, at deployment and through post-training. While fairness audits of reward models compare score levels across groups or accuracy on fixed, synthetically rewritten preference pairs, they do not test whether group differences change the answers each group receives. We propose PickGap, an audit protocol that moves fairness auditing from the scores a reward model assigns to the answers it picks for each group. PickGap compares best-of-N accuracy on the policy's own responses to each group's version of a question, swapping only the version the reward model reads to attribute the gap to it. We further propose SameSay, a label-free ranking distillation that trains the reward model, on a few hundred pairs, to rank responses to one group's version of a question as it ranks them for the other. In a case study of African American Vernacular English (AAVE) on three tasks and five reward models, PickGap shows AAVE speakers receiving worse answers in all 15 settings, including 12 where score audits judge the reward model favorable to AAVE. Across eight reward models, a published dialect audit is uncorrelated with this harm.

## Key Points

- PickGap audit: reward-model bias measured on answers users actually receive, not score levels

## Activation

the, harm, audits, cant, see, how, reward, model, 2612.02240
