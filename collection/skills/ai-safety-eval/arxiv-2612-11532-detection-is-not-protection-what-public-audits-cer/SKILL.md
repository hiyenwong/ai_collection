---
name: arxiv-2612-11532-detection-is-not-protection-what-public-audits-cer
description: 'Detection Is Not Protection: What Public Audits Certify After LLM Reranking (arXiv: 2612.11532)'
metadata:
  {
    "arxiv_id": "2612.11532",
    "utility": 0.89,
    "title": "Detection Is Not Protection: What Public Audits Certify After LLM Reranking",
    "authors": "Zhen Zhang, Yanliang Huang, Wenyuan Wu, Peng Xie, Amr Alanwar",
    "url": "https://arxiv.org/abs/2612.11532v1",
    "category": "ai-safety-eval",
    "published": "2026-12-07"
  }
---

# Detection Is Not Protection: What Public Audits Certify After LLM Reranking

**arXiv ID:** 2612.11532
**Authors:** Zhen Zhang, Yanliang Huang, Wenyuan Wu, Peng Xie, Amr Alanwar
**URL:** https://arxiv.org/abs/2612.11532v1
**Utility Score:** 0.89
**Category:** ai-safety-eval
**Published:** 2026-12-07

## Summary

What public audits certify after LLM reranking: correctness floor among accepted-system selectors can be zero even with calibrated scores.

Abstract: A reranker for large language model outputs selects one response from a candidate pool, while a public audit accepts or rejects the system using disclosed aggregate statistics. What does passing certify about correctness? On fixed candidate pools, we characterize the lowest correctness among all selectors matching an accepted record. This floor can be zero even for a perfectly calibrated score whose area under the receiver operating characteristic curve approaches one. A selector attaining it is also easy to accept: it can be chosen to randomize on no more prompts than the audit has independent statistics, so as prompts accumulate its record fluctuates less than that of a reference whose audited statistics vary on every prompt, and a region calibrated to the reference's sampling noise accepts it with probability tending to one. For discrete records, a failure-capacity criterion decides w

## Key Takeaways

- What public audits certify after LLM reranking: correctness floor among accepted-system selectors can be zero even with calibrated scores.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch ai safety eval.

## References

- arXiv: https://arxiv.org/abs/2612.11532v1
