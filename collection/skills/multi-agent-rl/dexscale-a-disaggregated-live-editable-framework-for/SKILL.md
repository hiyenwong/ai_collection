---
name: dexscale-a-disaggregated-live-editable-framework-for
description: "DexScale: A Disaggregated, Live-Editable Framework..."
tags: [cs.RO, cs.LG]
source: arxiv
arxiv_id: 2612.04162v1
utility: 0.87
published: 2026-12-02
---

# DexScale: A Disaggregated, Live-Editable Framework for Continual Robot Learning at Scale

**Authors:** Sam Mady, Mohak Bhardwaj, Asif Rana, Nicholas Blauch, Jessica Yin...
**Published:** 2026-12-02
**arXiv:** [2612.04162v1](https://arxiv.org/abs/2612.04162v1)
**Categories:** cs.RO, cs.LG
**Utility Score:** 0.87

## Abstract

Training a single high-frequency motor control policy that captures many skills with reinforcement learning (RL) increasingly requires many GPUs working together. Yet today's pipelines run simulation, data storage, and policy optimization as one tightly coupled job, making training at this scale both fragile and rigid: a single failed GPU or process brings down the entire job; every environment must be designed and tuned in advance; curricula are fixed before training starts; and correcting an environment error means restarting the entire job from its last checkpoint. We present DexScale, a framework that turns RL training from a fixed job into a persistent, live-editable process directed by researchers and large language model (LLM) agents. DexScale splits training into separate components (simulators that produce training data, a shared GPU buffer that stores it, and learners that update the policy) so that any of them can be updated, replaced, or scaled without stopping the job. Each edit specifies which parts of the running job it preserves and which it resets. LLM agents monitor the job continuously and revise its tasks, objectives, data sources, and compute on the fly, turning each observed behavior into the next experiment without a restart. This enables elastic co-training, in which one policy learns from a changing mix of tasks and data sources while the compute behind it grows or shrinks. We open-source the framework at [https://dex-scale-framework.github.io/](https

## Key Contributions

- Novel research in cs.RO, cs.LG
- Published 2026-12-02

## Activation

dexscale, disaggregated, liveeditable, framework, continual, robot, learning, scale
