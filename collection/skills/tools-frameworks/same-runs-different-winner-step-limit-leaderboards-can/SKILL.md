---
name: same-runs-different-winner-step-limit-leaderboards-can
description: "Same Runs, Different Winner: Step-Limit Leaderboards Can Pick the Wrong Coding Agent"
tags: [cs.AI, cs.SE]
source: arxiv
arxiv_id: 2612.06816v1
utility: 0.87
published: 2026-12-04
---

# Same Runs, Different Winner: Step-Limit Leaderboards Can Pick the Wrong Coding Agent

**Authors:** Amit Singh Bhatti, Vishal Vaddina
**Published:** 2026-12-04
**arXiv:** [2612.06816v1](https://arxiv.org/abs/2612.06816v1)
**Categories:** cs.AI, cs.SE
**Utility Score:** 0.87

## Abstract

Coding-agent leaderboards compare models under a step limit, and their charts estimate how each model would score with fewer steps by reading shorter limits off one longer run. The SWE-bench leaderboard's chart counts a task as solved at a limit only if the agent submitted a passing answer within that many steps (completion-only scoring). But an agent that runs out of steps still leaves code behind, and that code often already passes the hidden tests. We grade it instead (the stopped-state score). In a pre-registered test we stopped GPT-5.4-mini and MiniMax-M3 at a real 30-step limit on 150 held-out SWE-bench Verified tasks, under two agent harnesses, and scored the same runs both ways. The two scores name opposite winners: completion-only puts GPT-5.4-mini ahead by 22 and 32 points, while the code the runs left puts MiniMax-M3 ahead by 13 and 20. All four 95% intervals exclude zero, and

## Key Contributions

- Step-limit leaderboards pick wrong coding agents: stopped-state scoring (grade code left at the limit) flips winners vs completion-only scoring on SWE-bench-style runs
- Published 2026-12-04

## Activation

same, runs, different, winner, step, limit, leaderboards, can, utility-0.87
