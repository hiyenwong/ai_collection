---
name: steelyourheart-catching-llms-taking-shortcuts-in-vulner
description: "SteelYourHeart: Catching LLMs Taking Shortcuts in Vulnerability Detection"
tags: [cs.CR, cs.AI]
source: arxiv
arxiv_id: 2612.05531
utility: 0.86
published: 2026-12-03
---

# SteelYourHeart: Catching LLMs Taking Shortcuts in Vulnerability Detection

**Authors:** Run Hao, Zhuoran Tan
**Published:** 2026-12-03
**arXiv:** [2612.05531](https://arxiv.org/abs/2612.05531)
**Categories:** cs.CR, cs.AI
**Utility Score:** 0.86

## Abstract

Large language models (LLMs) are used to detect vulnerabilities and review security patches. In both tasks, a model may judge code safe because it contains a security check, or guard, without examining whether the check can be bypassed. Many vulnerability detection benchmarks primarily evaluate the correctness of model verdicts, without assessing whether their explanations correctly characterize the effectiveness of the guard. To address this gap, we introduce SteelYourHeart, a benchmark of 195 incomplete security fixes from 136 repositories. Each case provides code after an initial fix and uses a documented bypass closed by a follow-up patch as a reference for scoring model explanations. We evaluate four LLMs on the same cases in two settings. Both provide the vulnerability class and the relevant code, while patch review also presents the changes made by the initial patch as a proposed 

## Key Contributions

- SteelYourHeart: 195 incomplete security fixes show LLMs judge code safe because a guard exists without checking bypassability; benchmark scores explanations, not just verdicts
- Published 2026-12-03

## Activation

steelyourheart, catching, llms, taking, shortcuts, in, vulner, utility-0.86
