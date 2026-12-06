---
name: when-does-fine-tuning-overtake-prompting-an-accuracy
description: "When Does Fine-Tuning Overtake Prompting? An Accuracy and Cost Analysis of Small Language Models on Narrow Tasks"
tags: [cs.LG]
source: arxiv
arxiv_id: 2612.05231
utility: 0.86
published: 2026-12-03
---

# When Does Fine-Tuning Overtake Prompting? An Accuracy and Cost Analysis of Small Language Models on Narrow Tasks

**Authors:** Urs Spiegelhalter, Jörg K. H. Franke, Frank Hutter
**Published:** 2026-12-03
**arXiv:** [2612.05231](https://arxiv.org/abs/2612.05231)
**Categories:** cs.LG
**Utility Score:** 0.86

## Abstract

When small language models (SLMs) are deployed for narrow tasks, adapting them with a small number of labeled samples can substantially improve performance. Three adaptation families compete in this regime: in-context learning (ICL), parameter-efficient fine-tuning, and automatic prompt optimization (APO), yet no prior study compares all three at matched conditions. We compare three ICL selection strategies, fine-tuning using LoRA with per-task hyperparameter optimization, and the APO method GEPA across 17 narrow tasks, three Qwen3 model sizes, and data budgets up to 200 labeled samples. ICL sample efficiency largely saturates by 25-50 examples regardless of selection strategy, while fine-tuning keeps improving across the full budget range. Averaged over our task suite, approximately 50~labeled samples suffice for fine-tuning to overtake all ICL strategies, with the crossover occurring e

## Key Contributions

- Matched comparison of ICL vs LoRA fine-tuning vs APO (GEPA) on 17 narrow tasks x 3 Qwen3 sizes up to 200 labels; when adaptation beats prompting and at what cost
- Published 2026-12-03

## Activation

when, does, fine, tuning, overtake, prompting, an, accuracy, utility-0.86
