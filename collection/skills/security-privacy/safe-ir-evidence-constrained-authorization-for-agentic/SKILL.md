---
name: safe-ir-evidence-constrained-authorization-for-agentic
description: "SAFE-IR: Evidence-Constrained Authorization for Agentic Incident Recovery"
tags: [cs.SE, cs.AI]
source: arxiv
arxiv_id: 2612.05996
utility: 0.86
published: 2026-12-03
---

# SAFE-IR: Evidence-Constrained Authorization for Agentic Incident Recovery

**Authors:** Deepak Kumar Jain
**Published:** 2026-12-03
**arXiv:** [2612.05996](https://arxiv.org/abs/2612.05996)
**Categories:** cs.SE, cs.AI
**Utility Score:** 0.86

## Abstract

Language-model agents can propose operational fixes, but a plausible proposal is not authorization to change a production service. This article describes SAFE-IR, an open source Java and Spring Boot prototype that separates remediation proposals from a deterministic gate, Evidence-Constrained Remediation Authorization (ECRA). A rule-based or locally hosted Ollama proposer suggests an action; ECRA allows it, denies it, or holds it for human approval based on telemetry completeness, corroborating symptoms, and action risk. Across six fixed synthetic incidents, the gate removed both unsafe executions seen without it, but synthetic recoveries fell from five to two because approvals were never granted and denied proposals were never revised. In that synthetic evaluation, recovery is assigned by an oracle, not observed on running workloads, so these outcomes illustrate the tradeoff and do not 

## Key Contributions

- SAFE-IR: separates agent remediation proposals from a deterministic Evidence-Constrained gate (telemetry completeness, symptom corroboration, action risk) for incident recovery
- Published 2026-12-03

## Activation

safe, ir, evidence, constrained, authorization, for, agentic, utility-0.86
