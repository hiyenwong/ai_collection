---
name: evidenceagentbench-rubric-scored-evaluation-of-llm-agents
description: "EvidenceAgentBench: rubric-scored evaluation of LL..."
tags: [cs.CL, cs.AI]
source: arxiv
arxiv_id: 2611.37125v1
utility: 0.87
published: 2026-11-27
---

# EvidenceAgentBench: rubric-scored evaluation of LLM agents on clinical evidence synthesis

**Authors:** Abdurrahman Gumus
**Published:** 2026-11-27
**arXiv:** [2611.37125v1](https://arxiv.org/abs/2611.37125v1)
**Categories:** cs.CL, cs.AI
**Utility Score:** 0.87

## Abstract

Clinicians increasingly ask language models what the evidence says about a treatment, and agents that search the literature are now practical. Whether their answers match the best available synthesis, and state its certainty correctly, is rarely measured. EvidenceAgentBench is a benchmark of 65 clinical PICO questions from 50 Cochrane systematic reviews published between July and October 2026, newer than the published training cut-offs of major commercial models. An agent searches PubMed and Europe PMC and submits a structured answer, which an LLM judge grades criterion by criterion against an item-specific rubric: direction, estimate, GRADE certainty and its wording, harms, and penalties such as unretrieved citations and overclaiming. All inference and grading run locally. For four open-weight agents (780 Open and 160 Clean-room rollouts), mean Open scores, where the review can be found, were 0.839 to 0.895; no pair of agents could be ranked, and certainty-matched wording was the most frequent loss (19% to 33% of rollouts), worded too strongly in 78% of those answers. Answers that read the review failed in 2.3% of cases, against 29.8% of those that never retrieved it. With the review hidden and the tools stopped at its search date, scores fell to 0.320 to 0.570, and a run with twice the message budget showed that the Clean-room ranking depends on the budget. A second judge from another model family agreed with the first on 94% of Open criterion decisions and left the wording

## Key Contributions

- Novel research in cs.CL, cs.AI
- Published 2026-11-27

## Activation

evidenceagentbench, rubricscored, evaluation, agents, clinical, evidence, synthesis
