---
name: ontology-governed-epistemic-authorization-in
description: "Ontology-Governed Epistemic Authorization in Heterogeneous LLM Multi-Agent Syste"
tags: [arxiv, multi-agent-rl]
source: arxiv
arxiv_id: 2611.39555
utility: 1.0
published: 2026-12-02
---

# Ontology-Governed Epistemic Authorization in Heterogeneous LLM Multi-Agent Systems

**Authors:** Tao Shan, Huifeng Zhang, Jian Liu
**Published:** 2026-12-02
**arXiv:** [2611.39555](https://arxiv.org/abs/2611.39555)
**Utility Score:** 1.0
**Category:** multi-agent-rl

## Abstract

When several large language model (LLM) agents read the same evidence, they often disagree, and a multi-agent system (MAS) must merge their proposals into one shared state before anyone acts on it. The merge step is usually an implicit vote or an overwrite, and it can turn an unresolved question into a confident answer. We present a protocol that makes this step explicit and governable. Agents emit typed proposals in which Unknown and Conflicting are first-class values; a single credentialed role writes the shared state through a named transformation; and a completion-aware gate authorizes an action only when every way of filling the unresolved fields leads the policy to the same action, abstaining otherwise. We prove that a transformation which keeps more disagreement can never authorize more actions, and we give the conditions under which the gate is sound. Three controlled evaluations separate the contributions of the parts. Executing an explicit policy over the typed state, rather than asking an LLM to apply it, raises exact action recovery from 24.

## Key Points

- Ontology-governed epistemic authorization: typed proposals with Unknown/Conflicting states for MAS state merging

## Activation

ontology, governed, epistemic, authorization, in, 2611.39555
