---
name: beyond-reweighting-architectural-post-training-for
description: "Beyond Reweighting: Architectural Post-Training for Reasoning LLMs"
tags: [arxiv, nlp-llm]
source: arxiv
arxiv_id: 2612.02014
utility: 0.88
published: 2026-12-02
---

# Beyond Reweighting: Architectural Post-Training for Reasoning LLMs

**Authors:** BoHao Chen
**Published:** 2026-12-02
**arXiv:** [2612.02014](https://arxiv.org/abs/2612.02014)
**Utility Score:** 0.88
**Category:** nlp-llm

## Abstract

Adaptation of reasoning language models is dominated by data-driven post-training: parameter reweighting tunes the values of existing parameters and harness adaptation tunes the surrounding scaffold, but neither changes what the model computes. We propose Architectural Post-Training (APT), a post-training paradigm whose primary free variable is the architecture rather than the data: APT rewires the pretrained computation graph in place, freezes the backbone, and trains only the inserted modules, preserving the world knowledge and behavioral conventions acquired during pretraining and post-training while costing orders of magnitude less data and compute than training a new architecture from scratch. We validate the paradigm on two model families that are otherwise trained from scratch. Attaching a decision head to a long-context reasoning model turns it into an instant decision model that emits explicit probabilities over a small action set in a single step, replacing verbose chain-of-thought generation with committed decisions.

## Key Points

- Architectural post-training: rewires pretrained computation graph instead of data-driven parameter tuning

## Activation

beyond, reweighting, architectural, post, training, for, 2612.02014
