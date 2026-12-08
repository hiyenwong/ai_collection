---
name: arxiv-2612-11019-cats-evaluating-agentic-llms-without-rollouts-via
description: 'CATS: Evaluating Agentic LLMs Without Rollouts via Capability-Aware Trajectory Scoring (arXiv: 2612.11019)'
metadata:
  {
    "arxiv_id": "2612.11019",
    "utility": 0.92,
    "title": "CATS: Evaluating Agentic LLMs Without Rollouts via Capability-Aware Trajectory Scoring",
    "authors": "Wenkai Chen, Tianshu Li, Wenyong Huang, Yichun Yin, Lifeng Shang...",
    "url": "https://arxiv.org/abs/2612.11019v1",
    "category": "ai-agents",
    "published": "2026-12-07"
  }
---

# CATS: Evaluating Agentic LLMs Without Rollouts via Capability-Aware Trajectory Scoring

**arXiv ID:** 2612.11019
**Authors:** Wenkai Chen, Tianshu Li, Wenyong Huang, Yichun Yin, Lifeng Shang...
**URL:** https://arxiv.org/abs/2612.11019v1
**Utility Score:** 0.92
**Category:** ai-agents
**Published:** 2026-12-07

## Summary

CATS: evaluate agentic LLMs without live rollouts via capability-aware trajectory scoring; cheap fine-grained capability diagnosis.

Abstract: Standard LLM agent evaluation relies on costly live rollouts that primarily capture coarse-grained agentic capabilities and are impractical for unadapted base models. Recent work replaces rollouts with static trajectory scoring via next-token prediction, yet still struggles with fine-grained capability diagnosis and evaluation efficiency. To bridge this gap, we introduce Capability-Aware Trajectory Scoring (CATS), a zero-rollout framework for efficient, fine-grained capability diagnosis across both instruction-tuned and base models. CATS localizes distinct capability spans offline in verified teacher trajectories, projects them onto each candidate model's tokens, and aggregates their next-token rank signals to quantify each capability. To bound prefill cost and improve efficiency, CATS employs span-anchored \emph{First-$k$} selection to evaluate the union of each capability's earliest $k

## Key Takeaways

- CATS: evaluate agentic LLMs without live rollouts via capability-aware trajectory scoring; cheap fine-grained capability diagnosis.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch ai agents.

## References

- arXiv: https://arxiv.org/abs/2612.11019v1
