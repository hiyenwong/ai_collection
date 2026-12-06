---
name: take-it-with-a-grain-of-salt
description: "Take It with a Grain of Salt: When Watermarking Undermines Uncertainty Quantification for LLMs"
tags: [cs.CL, cs.AI, cs.LG]
source: arxiv
arxiv_id: 2612.06243
utility: 0.87
published: 2026-12-03
---

# Take It with a Grain of Salt: When Watermarking Undermines Uncertainty Quantification for LLMs

**Authors:** Mohit Singh Chauhan, Dylan Bouchard
**Published:** 2026-12-03
**arXiv:** [2612.06243](https://arxiv.org/abs/2612.06243)
**Categories:** cs.CL, cs.AI, cs.LG
**Utility Score:** 0.87

## Abstract

Uncertainty quantification (UQ) methods detect hallucinations by assigning each LLM response a confidence score based on its token probabilities, self-consistency among sampled responses, or the model's self-assessment. Regulation increasingly requires watermarking of LLM-generated text, which changes how the model selects tokens and thereby alters the signals that UQ methods rely on. We evaluate UQ on watermarked LLMs and find that its performance can drop considerably when confidence scores are computed from watermarked token probabilities or from repeated generations that share the same watermark key, two settings that users of commercial APIs may face. Under SynthID and GumbelSoft, mean AUROC over models and datasets decreases by 0.05--0.09 for token-probability-based scorers and by 0.10--0.15 for self-consistency scorers. To recover the performance of self-consistency scorers, the c

## Key Contributions

- Watermarking can break uncertainty quantification: watermarked token selection corrupts confidence, self-consistency and self-assessment signals used for hallucination detection
- Published 2026-12-03

## Activation

take, it, with, a, grain, of, salt, utility-0.87
