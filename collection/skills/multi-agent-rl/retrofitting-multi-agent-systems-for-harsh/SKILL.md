---
name: retrofitting-multi-agent-systems-for-harsh
description: "Retrofitting Multi-Agent Systems for Harsh Communication Environments via Latent"
tags: [arxiv, multi-agent-rl]
source: arxiv
arxiv_id: 2611.41454
utility: 0.87
published: 2026-12-02
---

# Retrofitting Multi-Agent Systems for Harsh Communication Environments via Latent Dynamics Prediction

**Authors:** Jingzhi Hu, Xinyuanmeng Yao, Yuntao Wang, Yiliang Liu, Zhou Su, Jun Luo
**Published:** 2026-12-02
**arXiv:** [2611.41454](https://arxiv.org/abs/2611.41454)
**Utility Score:** 0.87
**Category:** multi-agent-rl

## Abstract

Mobile multi-agent systems (MAS) overcome the partial observability of individual agents by communicating their local states through data packets over wireless links. Under severe interference and mobility-induced intermittent connectivity in harsh environments, communication may suffer extreme packet loss or even adversarial manipulation, cutting agents off from timely teammate information, misleading their decisions, and breaking down collaboration. We propose Herald, a lightweight neural module deployed at each agent, which retrofits a MAS pretrained under ideal communication with resilience to harsh environments through latent dynamics prediction. To reconstruct lost packets, Herald leverages the sequence-modeling capability of the Mamba-3 state-space model to capture the latent dynamics behind each agent's state, thereby predicting how it evolves across long and irregular gaps. As for each packet received from another agent, Herald checks the state information it carries against the learned dynamics and the packets received from other teammates, screening out manipulated ones before they distort the tracker.

## Key Points

- Latent-dynamics prediction retrofits MAS communication against harsh packet-loss environments

## Activation

retrofitting, multi, agent, systems, for, harsh, 2611.41454
