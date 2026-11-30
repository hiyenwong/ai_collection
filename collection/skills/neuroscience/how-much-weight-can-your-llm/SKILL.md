---
name: how-much-weight-can-your-llm
description: "How Much Weight Can Your LLM Bench? Benchmarking W..."
tags: [cs.LG, cs.CL]
source: arxiv
arxiv_id: 2611.36676v1
utility: 0.89
published: 2026-11-26
---

# How Much Weight Can Your LLM Bench? Benchmarking Weight-Space Programming on Open Language Models

**Authors:** Pedro Moreira, Leonida Lumburovska
**Published:** 2026-11-26
**arXiv:** [2611.36676v1](https://arxiv.org/abs/2611.36676v1)
**Categories:** cs.LG, cs.CL
**Utility Score:** 0.89

## Abstract

Large language models (LLMs) are improving rapidly and now solve increasingly complex tasks. However, much of this progress is concentrated in domains that models are explicitly trained for and tested on, such as mathematics and programming in Python and other widely used languages. On less explored tasks, such as rare programming languages, niche formats, and problems rarely seen in benchmarks, general-purpose LLMs are noticeably weaker. Weight-space programming (WSP) suggests a different route: an LLM reads and writes a neural network's weights directly, leveraging only forward passes, to achieve a desired behaviour. We introduce OpenWSP, a benchmark of 152 tasks that measures how well LLMs program weights (with an upcoming evaluation-only version of 500 tasks that will be kept private to prevent benchmaxing). In each task, an agent gets the weights of a small open language model (360M-1.7B parameters) in a Python kernel and, without gradients, must work out how the model was trained or modified, change a specific behaviour, or make it better at a skill scored on hidden held-out prompts. We evaluate ten frontier and open LLMs as WSP agents, one of them with and without thinking. On a 0-100 improvement index, the best agent tested, GPT-6.1 Sol, scores 51.0, and the best open-weights agent, Qwen3.8-27B, scores 7.5. Skill tasks are the hardest family for most agents. Still, on some tasks WSP manages to substantially improve the small models: when teaching a model new facts, si

## Key Contributions

- Novel research in cs.LG, cs.CL
- Published 2026-11-26

## Activation

much, weight, your, bench, benchmarking, weightspace, programming, open, language, models
