---
name: explanation-guided-distillation-for-human-aligned-llm-judges
description: "Explanation-Guided Distillation for Human-Aligned ..."
tags: [cs.AI, cs.CL]
source: arxiv
arxiv_id: 2611.37828v1
utility: 0.92
published: 2026-11-27
---

# Explanation-Guided Distillation for Human-Aligned LLM-Judges

**Authors:** Pouya M. Ghari, Heinrich Peters, Jialu Wang, Navid Hashemi, Alireza Hashemi...
**Published:** 2026-11-27
**arXiv:** [2611.37828v1](https://arxiv.org/abs/2611.37828v1)
**Categories:** cs.AI, cs.CL
**Utility Score:** 0.92

## Abstract

Large language models (LLMs) are increasingly used as automated evaluators designed to emulate human judgment, yet reliably matching human ratings remains a challenge. Prompted LLM judges often lack task-specific supervision, while specialized reward models are prone to overfitting. We propose Exp-Eval, a framework that combines the strengths of both approaches by distilling structured, criterion-level explanations from a strong LLM judge into lightweight models trained on task-specific supervised data. The system decomposes evaluation into two components: a rating module that predicts human scores and an explainer module that generates structured evidence to support those predictions. To promote the usefulness of the explanations and encourage exploration of the explanation space, Exp-Eval introduces an RLHF-based training procedure for the explainer module. The explainer is first fine-tuned on teacher-generated explanations and then refined via RLHF, using a reward signal provided by the rating module, which is constructed based on observed ratings in the supervised data. To improve robustness under distribution shift, we introduce an online active ensembling strategy that dynamically combines the rating module's scores with the teacher's ratings under a label query-budget, with provable sublinear regret guarantees. Experiments across diverse domains show that Exp-Eval improves correlation with human judgments over strong LLM-as-a-judge baselines while maintaining efficienc

## Key Contributions

- Novel research in cs.AI, cs.CL
- Published 2026-11-27

## Activation

explanationguided, distillation, humanaligned, llmjudges
