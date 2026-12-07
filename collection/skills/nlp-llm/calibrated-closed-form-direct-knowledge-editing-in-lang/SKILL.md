---
name: calibrated-closed-form-direct-knowledge-editing-in-lang
description: "Calibrated Closed-Form Direct Knowledge Editing in Language Models"
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.06650v1
utility: 0.87
published: 2026-12-04
---

# Calibrated Closed-Form Direct Knowledge Editing in Language Models

**Authors:** Martin Schröder
**Published:** 2026-12-04
**arXiv:** [2612.06650v1](https://arxiv.org/abs/2612.06650v1)
**Categories:** cs.AI
**Utility Score:** 0.87

## Abstract

BRaiN trains, serves, and edits language models without additional training runs for editing. It writes and erases factual associations, preserves selected behaviour during edits, and transfers knowledge from a fine-tuned model to its base as a compact patch. Each edit uses one least-squares solve per layer across a band of MLP output projections. A short gradient search on a single residual-stream vector determines the desired change at the subject key. The solve penalises changes to projection outputs on preserved text and held keys, with weights calibrated to write a specified fraction of each change. The resulting low-rank adapter can be served alongside the base or merged into it. We describe the method, supported edit types, and implementation across five architecture families, and evaluate each experiment in three runs on an A100. On Qwen3-0.6B, all six invented facts hold after e

## Key Contributions

- BRaiN: calibrated closed-form knowledge editing - one least-squares solve per layer writes/erases facts and transfers fine-tuned knowledge as compact patches
- Published 2026-12-04

## Activation

calibrated, closed, form, direct, knowledge, editing, in, lang, utility-0.87
