---
name: what-does-my-plan-change-learning-plan-conditioned
description: "What Does My Plan Change? Learning Plan-Conditioned Agent Responses from Matched Interventions"
tags: [cs.CV, cs.LG, cs.RO]
source: arxiv
arxiv_id: 2612.05887
utility: 0.86
published: 2026-12-03
---

# What Does My Plan Change? Learning Plan-Conditioned Agent Responses from Matched Interventions

**Authors:** Changjie Liu, Zhuolin Liu, Haobo Zhang, Nan Li...
**Published:** 2026-12-03
**arXiv:** [2612.05887](https://arxiv.org/abs/2612.05887)
**Categories:** cs.CV, cs.LG, cs.RO
**Utility Score:** 0.86

## Abstract

Interactive planners query motion predictors with candidate ego plans, yet these predictors are trained on driving logs in which each state is observed under a single ego plan. We show in simulation that, at a fixed training budget, such supervision leaves a plan-conditioned forecaster nearly blind to the plan. On held-out CARLA scenes, a pretrained forecaster with a plan pathway recovers at most 14% of the agents' response to an alternative plan, even when it is trained on the futures realized under both plans with the same budget as our model. We obtain the missing supervision through matched interventions, which execute two plans from the same simulator state. Each plan is executed twice so that spontaneous switches in the simulated traffic are not mistaken for responses. On these pairs, we train Action-Agent Relational Injection (AARI), a small module through which a frozen Motion Tr

## Key Contributions

- Plan-conditioned forecasters trained on single-plan logs are nearly blind to the ego plan (max 14% response recovery); matched interventions create the missing counterfactual supervision
- Published 2026-12-03

## Activation

what, does, my, plan, change, learning, plan, conditioned, utility-0.86
