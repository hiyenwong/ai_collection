---
name: arxiv-2612-10844-ipd-iterative-prompt-distillation-for-online-domai
description: 'IPD: Iterative-Prompt Distillation for Online Domain Adaptation (arXiv: 2612.10844)'
metadata:
  {
    "arxiv_id": "2612.10844",
    "utility": 0.87,
    "title": "IPD: Iterative-Prompt Distillation for Online Domain Adaptation",
    "authors": "Yuhang Wu",
    "url": "https://arxiv.org/abs/2612.10844v1",
    "category": "multi-agent-rl",
    "published": "2026-12-07"
  }
---

# IPD: Iterative-Prompt Distillation for Online Domain Adaptation

**arXiv ID:** 2612.10844
**Authors:** Yuhang Wu
**URL:** https://arxiv.org/abs/2612.10844v1
**Utility Score:** 0.87
**Category:** multi-agent-rl
**Published:** 2026-12-07

## Summary

IPD: iterative-prompt distillation, input-side online learning alternative to GRPO without weight updates or rollouts.

Abstract: Prompt optimization refines instructions on the input side while keeping model weights frozen, adding prompt overhead at inference; output-side online reinforcement learning such as Group Relative Policy Optimization (GRPO) updates weights from outcome rewards, but fixes the prompt and requires multi-sample rollouts. We introduce Iterative-Prompt Distillation (IPD), an input-side online learning method for lightweight domain adaptation prior to fine-tuning. IPD maintains an evolving guidance state comprising cross-task rules, task hints, and solved examples, periodically validates teacher snapshots and guidance edits on a small dev set, and selectively runs the frozen guided teacher only on student mistakes. Verified corrections are distilled into a LoRA adapter via a three-term KL objective before discarding all guidance at deployment. Across 10 held-out targets in three domains on Qwen

## Key Takeaways

- IPD: iterative-prompt distillation, input-side online learning alternative to GRPO without weight updates or rollouts.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch multi agent rl.

## References

- arXiv: https://arxiv.org/abs/2612.10844v1
