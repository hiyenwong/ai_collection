---
name: arxiv-2612-11370-careful-with-your-decisions-attacking-llms-with-sh
description: 'Careful with your Decisions: Attacking LLMs with Shared-backbone Decision Models (arXiv: 2612.11370)'
metadata:
  {
    "arxiv_id": "2612.11370",
    "utility": 0.85,
    "title": "Careful with your Decisions: Attacking LLMs with Shared-backbone Decision Models",
    "authors": "Yusuf Hussein, Kobe Sauwens, Tim Van hamme, Lieven Desmet",
    "url": "https://arxiv.org/abs/2612.11370v1",
    "category": "ai-safety-eval",
    "published": "2026-12-07"
  }
---

# Careful with your Decisions: Attacking LLMs with Shared-backbone Decision Models

**arXiv ID:** 2612.11370
**Authors:** Yusuf Hussein, Kobe Sauwens, Tim Van hamme, Lieven Desmet
**URL:** https://arxiv.org/abs/2612.11370v1
**Utility Score:** 0.85
**Category:** ai-safety-eval
**Published:** 2026-12-07

## Summary

Shared-backbone decision models as effective surrogates for jailbreaking/prompt-injection attacks on provider LLMs.

Abstract: Model providers expose large language models (LLMs) as black boxes, through APIs that return little more than the model's output. This makes attacks such as jailbreaking, prompt injection, and model distillation more difficult and expensive. We show that decision models (DMs) that share a backbone with a provider's LLM are effective surrogates for these attacks. A DM responds to natural language questions by deciding between a user-defined set of options and providing a confidence score alongside its decision at a lower cost per query than LLMs. We present a newly emerging attack vector in which a black-box attacker is able to use a DM that shares a backbone with a target LLM as a surrogate model for attacking the target. Our results show that by integrating a decision model into existing attack methods, an attacker is able to significantly reduce the number of queries to the target LLM 

## Key Takeaways

- Shared-backbone decision models as effective surrogates for jailbreaking/prompt-injection attacks on provider LLMs.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch ai safety eval.

## References

- arXiv: https://arxiv.org/abs/2612.11370v1
