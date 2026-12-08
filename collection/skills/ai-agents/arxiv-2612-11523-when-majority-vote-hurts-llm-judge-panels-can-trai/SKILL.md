---
name: arxiv-2612-11523-when-majority-vote-hurts-llm-judge-panels-can-trai
description: 'When Majority Vote Hurts: LLM-Judge Panels Can Trail a Single Judge under Frozen Evaluation Protocols (arXiv: 2612.11523)'
metadata:
  {
    "arxiv_id": "2612.11523",
    "utility": 0.87,
    "title": "When Majority Vote Hurts: LLM-Judge Panels Can Trail a Single Judge under Frozen Evaluation Protocols",
    "authors": "Zijia Wang, Linfeng He, Wenhao Hui, Haoran Liu, Yufei Luo",
    "url": "https://arxiv.org/abs/2612.11523v1",
    "category": "ai-agents",
    "published": "2026-12-07"
  }
---

# When Majority Vote Hurts: LLM-Judge Panels Can Trail a Single Judge under Frozen Evaluation Protocols

**arXiv ID:** 2612.11523
**Authors:** Zijia Wang, Linfeng He, Wenhao Hui, Haoran Liu, Yufei Luo
**URL:** https://arxiv.org/abs/2612.11523v1
**Utility Score:** 0.87
**Category:** ai-agents
**Published:** 2026-12-07

## Summary

LLM-judge panels: five-vendor frontier majority vote can trail a single well-chosen judge under frozen evaluation protocols.

Abstract: Aggregating multiple large language model (LLM) judges by majority vote, the "LLM-as-a-jury" recipe, is widely assumed to beat any single judge. We test this assumption on adversarial AgentDojo agent-trace evaluation with the panel, judge prompt, and aggregation rule fixed before scoring, and we find the opposite ordering: the five-vendor frontier majority trails a single judge selected on labeled data by cross-fitting by $+0.084$ balanced accuracy (cluster CI $[-.008,.155]$), and trails a judge frozen before the final trace batch by $+0.110$ (CI $[.032,.185]$) on fresh injections of previously seen tasks. We prove why votes alone cannot avert this: judge accuracy and error dependence are not identifiable from unlabeled votes, and committing to the majority or to one judge from votes alone is minimax-hard ($K=3$, worst-case regret $\geq 1/20$, machine-checked). A small audit set improves

## Key Takeaways

- LLM-judge panels: five-vendor frontier majority vote can trail a single well-chosen judge under frozen evaluation protocols.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch ai agents.

## References

- arXiv: https://arxiv.org/abs/2612.11523v1
