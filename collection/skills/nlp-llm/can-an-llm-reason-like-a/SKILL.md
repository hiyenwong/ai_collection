---
name: can-an-llm-reason-like-a
description: "Can an LLM Reason Like a Lawyer? Benchmarking the ..."
tags: [cs.CL, cs.AI]
source: arxiv
arxiv_id: 2611.37706v1
utility: 0.92
published: 2026-11-27
---

# Can an LLM Reason Like a Lawyer? Benchmarking the ability of LLMs to map the facts of a case to the elements of the applicable legal rule

**Authors:** Shounak Paul, Seungeon Lee, Christoph Engel, Krishna P. Gummadi
**Published:** 2026-11-27
**arXiv:** [2611.37706v1](https://arxiv.org/abs/2611.37706v1)
**Categories:** cs.CL, cs.AI
**Utility Score:** 0.92

## Abstract

Legal judgment prediction has made substantial progress in recent years, yet existing work evaluates whether models reach correct conclusions rather than whether they reason correctly. The core of legal decision-making is the mapping of case facts to the elements of an applicable legal provision, a step that prior benchmarks neglect. We introduce LegalReasoningBench, the first benchmark that tests legal syllogism from the perspective of mapping facts of a case to the elements of doctrine. Our benchmark is built on 375 judgments of the European Court of Human Rights (ECtHR) discussing Art. 11 ECHR on freedom of assembly. We exploit that the court routinely splits the decision in a stage reporting the facts of the case, and an evaluation stage in which it uses these facts selectively for justification. We give the (preprocessed) list of facts to 10 downstream LLMs and evaluate their justifications. The pipeline is validated by three expert legal annotators. Downstream models are reasonably accurate in predicting whether Art. 11 has been violated, and which elements of doctrine are critical, but perform substantially worse at attributing specific facts to doctrinal elements. Essentially they make the right decision, but for the wrong reasons. This weakness is invisible under standard evaluation metrics. Our pipeline can easily be adapted to any legal rule that follows the Civil law tradition, i.e. to legal reasoning that requires the mapping of facts to an abstract legal rule.

## Key Contributions

- Novel research in cs.CL, cs.AI
- Published 2026-11-27

## Activation

reason, like, lawyer, benchmarking, ability, llms, facts, case, elements, applicable
