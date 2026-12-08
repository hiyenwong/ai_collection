---
name: arxiv-2612-10994-recursive-task-evolution-learner-guided-task-const
description: 'Recursive Task Evolution: Learner-Guided Task Construction for Terminal Agents (arXiv: 2612.10994)'
metadata:
  {
    "arxiv_id": "2612.10994",
    "utility": 0.92,
    "title": "Recursive Task Evolution: Learner-Guided Task Construction for Terminal Agents",
    "authors": "Derek Li, Shaopeng Guo, Chen Zhong, Zhenhang Weng, Siyu Qi...",
    "url": "https://arxiv.org/abs/2612.10994v1",
    "category": "ai-agents",
    "published": "2026-12-07"
  }
---

# Recursive Task Evolution: Learner-Guided Task Construction for Terminal Agents

**arXiv ID:** 2612.10994
**Authors:** Derek Li, Shaopeng Guo, Chen Zhong, Zhenhang Weng, Siyu Qi...
**URL:** https://arxiv.org/abs/2612.10994v1
**Utility Score:** 0.92
**Category:** ai-agents
**Published:** 2026-12-07

## Summary

RTE: recursive task evolution - a terminal agent attempts existing tasks to decide which new training tasks to build next.

Abstract: Environment scaling expands the set of executable tasks available for training terminal agents. We introduce Recursive Task Evolution (RTE), which uses a model's attempts on existing tasks to decide what to build next. A terminal agent's attempts can reveal operations it misses and intermediate states where it could use more practice. RTE uses these signals to decide what new training tasks should require and where they should begin. Skill grafting adapts an existing task to require a skill the model struggles to apply, while state grafting builds a new task from an intermediate state the model reached. Tasks constructed in one round can seed the next. An Environment Builder implements each change, and a separate Verifier Author writes tests from the public instructions and the resulting environment. We perform two rounds of evolution and use a total of 5.8k reviewed trajectories for sup

## Key Takeaways

- RTE: recursive task evolution - a terminal agent attempts existing tasks to decide which new training tasks to build next.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch ai agents.

## References

- arXiv: https://arxiv.org/abs/2612.10994v1
