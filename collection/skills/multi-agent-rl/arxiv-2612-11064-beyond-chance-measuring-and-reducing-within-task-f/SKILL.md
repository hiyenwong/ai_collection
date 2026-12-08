---
name: arxiv-2612-11064-beyond-chance-measuring-and-reducing-within-task-f
description: 'Beyond Chance: Measuring and Reducing Within-Task Forgetting in RLVR (arXiv: 2612.11064)'
metadata:
  {
    "arxiv_id": "2612.11064",
    "utility": 0.89,
    "title": "Beyond Chance: Measuring and Reducing Within-Task Forgetting in RLVR",
    "authors": "Zhijie Xia, Samuel Oliveira, Haruto Tanaka, A. Rupam Mahmood",
    "url": "https://arxiv.org/abs/2612.11064v1",
    "category": "multi-agent-rl",
    "published": "2026-12-07"
  }
---

# Beyond Chance: Measuring and Reducing Within-Task Forgetting in RLVR

**arXiv ID:** 2612.11064
**Authors:** Zhijie Xia, Samuel Oliveira, Haruto Tanaka, A. Rupam Mahmood
**URL:** https://arxiv.org/abs/2612.11064v1
**Utility Score:** 0.89
**Category:** multi-agent-rl
**Published:** 2026-12-07

## Summary

Within-task forgetting in RLVR: Dr.GRPO at default LR forgets within the same run; new measurement accounts for sampling error.

Abstract: Recent work has found models trained with Reinforcement Learning with Verifiable Rewards (RLVR) forget what they learned during training within the same run. We propose a new measurement that counts this within-task forgetting, while accounting for the sampling error of prompt completions. Our measurement confirms that forgetting occurs when training using Dr.\ GRPO with the default learning rate of verl. It detects no forgetting while validation accuracy makes the first 90\% of its gain, and most of the forgetting builds up after accuracy has plateaued. We investigate whether imposing a KL penalty reduces forgetting, and find that holding the policy close to its plateau weights reduces forgetting but reduces further learning just as much. To study the causes of such forgetting, we split each optimizer step into an expected update and update noise. By freezing Adam's second moment and va

## Key Takeaways

- Within-task forgetting in RLVR: Dr.GRPO at default LR forgets within the same run; new measurement accounts for sampling error.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch multi agent rl.

## References

- arXiv: https://arxiv.org/abs/2612.11064v1
