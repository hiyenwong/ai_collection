---
name: dont-model-the-price-model-the
description: "Don't Model the Price, Model the Investors: Price ..."
tags: [cs.AI, cs.LG, q-fin.CP]
source: arxiv
arxiv_id: 2611.37390v1
utility: 0.95
published: 2026-11-27
---

# Don't Model the Price, Model the Investors: Price Forecasting through Agent Role Learning with On-Policy Distillation

**Authors:** Kelvin J. L. Koa, Ziling Liu, Yuncong Liu, Zhengxi Qian, Shengqiong Wu...
**Published:** 2026-11-27
**arXiv:** [2611.37390v1](https://arxiv.org/abs/2611.37390v1)
**Categories:** cs.AI, cs.LG, q-fin.CP, q-fin.TR
**Utility Score:** 0.95

## Abstract

To date, there is limited theoretical justification to show that there exists any reliable way to reason over market information to forecast asset prices. In this work, we propose a new paradigm by forecasting prices by modeling investor behavior in response to market information. RoleCast represents the market as investor archetypes, trains an LLM agent to simulate each archetype's portfolio actions from real-life 13F disclosures, and aggregates these actions into simulated market demand that can yield price forecasts through a closed-form equation. Imitating real investors poses two challenges: investor mandates are private, leaving no direct supervision for specifying agent roles, and the reasoning behind disclosed actions is unobservable, leaving only a sparse reward per decision. RoleCast tackles these in two stages: it searches generated candidate role personas for the one whose optimized agent best reproduces the archetype's disclosed decisions, then uses this agent as a teacher that grades every token of a student's own reasoning traces, providing dense feedback on its thinking process. Experiments on U.S. equities show that RoleCast outperforms state-of-the-art reasoning LLMs that forecast prices directly.

## Key Contributions

- Novel research in cs.AI, cs.LG
- Published 2026-11-27

## Activation

dont, model, price, model, investors, price, forecasting, through, agent, role
