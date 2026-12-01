---
name: the-context-flywheel-growing-an-enterprise
description: "The Context Flywheel: Growing an Enterprise Securi..."
tags: [cs.CR, cs.AI]
source: arxiv
arxiv_id: 2611.40842v1
utility: 0.85
published: 2026-11-30
---

# The Context Flywheel: Growing an Enterprise Security Brain from Its Own Investigations

**Authors:** Boris Plotnikov, Ben Benhemo, Gal Engelberg, Leon Goldberg
**Published:** 2026-11-30
**arXiv:** [2611.40842v1](https://arxiv.org/abs/2611.40842v1)
**Categories:** cs.CR, cs.AI
**Utility Score:** 0.85

## Abstract

Security agents increasingly investigate an organization through an enterprise security brain, a context layer: a shared model of its assets and their relationships, built in advance so agents do not reconstruct them from raw product data for each question. The brain can answer only through the relationships it already models. When an investigation needs one it lacks, such as which deployment created a vulnerable function, the agent works it out with its own query, uses it once and discards it, so the next investigation repeats the work. We call this the modeling gap. Closing it raises three challenges: effectiveness, to what extent a relationship learned in one organization can be used in the model all organizations share; precision, how many of the agents' proposals are correct when one wrong relationship misleads every later investigation; and scale, admitting them without expert review growing with every investigation. We present the context flywheel, a system that increases the brain's knowledge with use. It identifies the relationship patterns agents work out, removes malformed and already-modeled candidates automatically, and sends the rest to an expert; each accepted pattern then serves every later investigation in every organization. After each review, the expert's recurring reasons for rejection become rules that remove the same mistakes automatically and guide a language-model judge, so later reviews start from fewer candidates. We evaluated the flywheel on 656 can

## Key Contributions

- Novel research in cs.CR, cs.AI
- Published 2026-11-30

## Activation

context, flywheel, growing, enterprise, security, brain, investigations
