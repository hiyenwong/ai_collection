---
name: arxiv-2612-10937-judgefolio-weighting-llm-judges-like-a-portfolio-w
description: 'JudgeFolio: Weighting LLM Judges Like a Portfolio with Training Priors Across Labeling Budgets (arXiv: 2612.10937)'
metadata:
  {
    "arxiv_id": "2612.10937",
    "utility": 0.86,
    "title": "JudgeFolio: Weighting LLM Judges Like a Portfolio with Training Priors Across Labeling Budgets",
    "authors": "Chao Li, Yong Guan, Yingying Yu, Zhiyang Wang",
    "url": "https://arxiv.org/abs/2612.10937v1",
    "category": "ai-safety-eval",
    "published": "2026-12-07"
  }
---

# JudgeFolio: Weighting LLM Judges Like a Portfolio with Training Priors Across Labeling Budgets

**arXiv ID:** 2612.10937
**Authors:** Chao Li, Yong Guan, Yingying Yu, Zhiyang Wang
**URL:** https://arxiv.org/abs/2612.10937v1
**Utility Score:** 0.86
**Category:** ai-safety-eval
**Published:** 2026-12-07

## Summary

JudgeFolio: weighting LLM judges like a portfolio by Sharpe ratio across labeling budgets.

Abstract: LLM judges that label items in place of human annotators are usually weighted equally, or by their accuracy on a few hand-labeled items. We cast judge weighting as a portfolio problem. Each judge is an asset whose return on an item is its correctness (1 or 0) minus the chance level. We propose JudgeFolio, to our knowledge the first method that selects and weights LLM judges by maximizing the Sharpe ratio of this portfolio, whose denominator grows when judges err together. The mean and covariance of judge returns are poorly estimated from a few labeled items, so JudgeFolio takes a training prior for each from historical tasks. The skill prior transfers only the part of a judge's historical accuracy not explained by agreement with the judges' majority vote; the correlation prior is the average correlation of judge returns. Both carry less weight as more items are labeled. JudgeFolio-1 is a

## Key Takeaways

- JudgeFolio: weighting LLM judges like a portfolio by Sharpe ratio across labeling budgets.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch ai safety eval.

## References

- arXiv: https://arxiv.org/abs/2612.10937v1
