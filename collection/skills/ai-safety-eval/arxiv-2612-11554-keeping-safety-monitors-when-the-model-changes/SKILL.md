---
name: arxiv-2612-11554-keeping-safety-monitors-when-the-model-changes
description: 'Keeping Safety Monitors When the Model Changes (arXiv: 2612.11554)'
metadata:
  {
    "arxiv_id": "2612.11554",
    "utility": 0.9,
    "title": "Keeping Safety Monitors When the Model Changes",
    "authors": "Antonio-Gabriel Chacón Menke, Marcos Galván-López",
    "url": "https://arxiv.org/abs/2612.11554v1",
    "category": "ai-safety-eval",
    "published": "2026-12-07"
  }
---

# Keeping Safety Monitors When the Model Changes

**arXiv ID:** 2612.11554
**Authors:** Antonio-Gabriel Chacón Menke, Marcos Galván-López
**URL:** https://arxiv.org/abs/2612.11554v1
**Utility Score:** 0.90
**Category:** ai-safety-eval
**Published:** 2026-12-07

## Summary

Linear activation detectors for runtime safety monitoring: keeping monitors aligned when the base model changes.

Abstract: Linear detectors on an LLM's activations can scan every reply for safety-relevant behaviours, such as harmful content, prompt injection or a drift away from its assistant persona. They are cheap to run and can give a signal before the model finishes replying, which makes them a practical runtime defence for deployed models. A team that relies on these usually scans for multiple behaviours, and each detector works only on the model it was trained on. When the team moves to a different model, for example a new release or a larger size, it has to train every detector again. This means extracting the new model's activations on every labelled set, and sometimes those texts are private or no longer available. We test whether translating the detectors is a viable alternative. A ridge regression between the two models' activations, fit on a few hundred ordinary user chats with no labels, can tur

## Key Takeaways

- Linear activation detectors for runtime safety monitoring: keeping monitors aligned when the base model changes.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch ai safety eval.

## References

- arXiv: https://arxiv.org/abs/2612.11554v1
