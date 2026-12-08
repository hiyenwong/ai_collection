---
name: arxiv-2612-11264-unguided-automatic-jailbreaking
description: 'Unguided Automatic Jailbreaking (arXiv: 2612.11264)'
metadata:
  {
    "arxiv_id": "2612.11264",
    "utility": 0.9,
    "title": "Unguided Automatic Jailbreaking",
    "authors": "Amos Groß, Daniele Lunghi, Jordan Samhi, Jacques Klein, Tegawendé F. Bissyandé",
    "url": "https://arxiv.org/abs/2612.11264v1",
    "category": "ai-safety-eval",
    "published": "2026-12-07"
  }
---

# Unguided Automatic Jailbreaking

**arXiv ID:** 2612.11264
**Authors:** Amos Groß, Daniele Lunghi, Jordan Samhi, Jacques Klein, Tegawendé F. Bissyandé
**URL:** https://arxiv.org/abs/2612.11264v1
**Utility Score:** 0.90
**Category:** ai-safety-eval
**Published:** 2026-12-07

## Summary

Unguided automatic jailbreaking: dropping prescribed strategies and fixed interaction structures finds stronger jailbreaks.

Abstract: Malicious users can manipulate LLMs into producing harmful outputs through crafted prompts, known as jailbreaks. To search the vast prompt space, automated red-teaming prescribes strategies that tell the attacker how to build jailbreaks and fixes an interaction structure that governs how its messages are spread across sessions with the target. Both constraints limit how far the attacker can adapt to the target's responses, a cost prior work has largely treated as negligible. We challenge this with TabulaRasa, an attacker that receives neither a strategy nor a prescribed interaction structure and builds jailbreaks however it sees fit, using only black-box access and a small uncensored open-weight model on a single consumer-grade machine. Across every attacker-victim pair we test, it matches or beats state-of-the-art baselines, and adding strategies does not help. It jailbreaks well-defend

## Key Takeaways

- Unguided automatic jailbreaking: dropping prescribed strategies and fixed interaction structures finds stronger jailbreaks.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch ai safety eval.

## References

- arXiv: https://arxiv.org/abs/2612.11264v1
