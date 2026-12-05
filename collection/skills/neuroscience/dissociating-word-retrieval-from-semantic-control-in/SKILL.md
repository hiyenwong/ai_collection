---
name: dissociating-word-retrieval-from-semantic-control-in
description: "Dissociating word retrieval from semantic control in lesioned language models"
tags: [cs.CL, cs.LG, cs.NE]
source: arxiv
arxiv_id: 2612.02466
utility: 0.88
published: 2026-11-03
---

# Dissociating word retrieval from semantic control in lesioned language models

**Authors:** 
**Published:** 2026-11-03
**arXiv:** [2612.02466](https://arxiv.org/abs/2612.02466)
**Categories:** cs.CL, cs.LG, cs.NE
**Utility Score:** 0.88

## Abstract

Semantic dementia (SD) and stroke-induced semantic aphasia (SA) impair the same semantic tasks with opposite clinical markers: SD impairs rare words most, whereas SA impairs choices against strong semantic distractors. Whether clinical markers separate lost conceptual knowledge from impaired access remains unresolved. We lesioned a pretrained mixture-of-experts language model (Qwen3-30B-A3B-Instruct-2507) with no built-in division of labor, so we knew exactly what we damaged. Using only these two contrasts on screening items, we localized two disjoint component sets and evaluated sealed held-out items against matched random sets. Disabling seven late-layer experts and one attention head selectively lowered the probability of rare target names from definitions without detectable loss in word-to-definition comprehension, and increased reliance on initial-letter cues, consistent with impaired word retrieval rather than degraded concepts. Disabling four middle-layer attention heads selectively impaired choices against strong distractors and, where the model generates its answer, raised misleading-cue cost, barely changing valid-cue benefit, consistent with impaired response selection. An exploratory check on Phi-3.5-MoE reproduced the naming-versus-comprehension profile but not the choice profile. Neither lesion reproduced the larger cue benefit, associative naming errors, or contextual-diversity effect of SA, or the cross-task concept failure and poor cue recovery of SD. Among m

## Key Contributions

- Lesioned Qwen3-30B MoE reproduces semantic dementia vs stroke-aphasia double dissociation; 7 late-layer experts + 1 attention head dissociate word retrieval from semantic control
- Published 2026-11-03

## Activation

dissociating, word, retrieval, from, semantic, control, in, utility-0.88
