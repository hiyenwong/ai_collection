---
name: medlean-a-modest-step-toward-reviving-formal
description: "MedLean: A Modest Step Toward Reviving Formal Medical Verification as a Safety World Model in the Era of MLLMs"
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.06157
utility: 0.85
published: 2026-12-03
---

# MedLean: A Modest Step Toward Reviving Formal Medical Verification as a Safety World Model in the Era of MLLMs

**Authors:** 
**Published:** 2026-12-03
**arXiv:** [2612.06157](https://arxiv.org/abs/2612.06157)
**Categories:** cs.AI
**Utility Score:** 0.85

## Abstract

Formal medical verification encodes clinical guidelines into mathematical logic to audit care plans, yet traditional tools stalled under heavy coding burdens, manual record extraction, and opaque outputs. Conversely, multimodal and large language models (MLLMs and LLMs) excel at clinical text processing but still release contraindicated therapies under missing tests and omit mandatory clinical duties. We investigate whether formal medical verification can be revived alongside MLLMs as their interactive safety world model. Focusing on oncology, we introduce MedLean, a two-stage Lean 4 framework comprising an offline compiler and Z3 full-space auditor (MedLean-Compiler) over four NCCN and CSCO guidelines (1,861 executable rules) and an online verification kernel proved across 23 machine-checked theorems (MedLean-Verifier). Static auditing uncovers 362 binary negative-default leaks alongside genuine published-guideline contradictions. Across 428 multi-cancer cases with DeepSeek-V4.1-Flash and GPT-6.2-Astra, MedLean drives high-risk releases to 0% and lifts whole-plan certification to 98.4% and 100%. Binary rule engines actively degrade mandatory-duty completion below unverified LLMs, and safety-first models achieve full base certification partly through conservative omission unless paired with consultation-target accountability.

## Key Contributions

- MedLean: Lean 4 compiler + Z3 full-space auditor revives formal medical verification as interactive safety world model for MLLM care-plan agents (NCCN/CSCO)
- Published 2026-12-03

## Activation

medlean, a, modest, step, toward, reviving, formal, utility-0.85
