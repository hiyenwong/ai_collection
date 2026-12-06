---
name: when-small-tool-using-agents-flag-a-corrupted
description: "When Small Tool-Using Agents Flag a Corrupted Result Yet Act On It:A Knowledge--Action Gap on Tabular and SQL Tools"
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.04866
utility: 0.86
published: 2026-12-03
---

# When Small Tool-Using Agents Flag a Corrupted Result Yet Act On It:A Knowledge--Action Gap on Tabular and SQL Tools

**Authors:** Yuze Gao, Yu Yuan
**Published:** 2026-12-03
**arXiv:** [2612.04866](https://arxiv.org/abs/2612.04866)
**Categories:** cs.AI
**Utility Score:** 0.86

## Abstract

Small ($\leq$8B) language-model agents are cheap enough to run as the execution layer of data pipelines, calling SQL engines, table readers, and calculators. What happens when a tool lies to them? We study one specific failure: the agent \emph{says} the result is corrupted, then uses it anyway. A corrupted-tool-result harness injects three corruption types (\textsc{fabricated\_success}, \textsc{wrong\_cell}, \textsc{plausible\_stale}) into otherwise faithful tool outputs; a paired design elicits, on the same item, a verbalized trust judgment and a task continuation, and measures the conditioned acceptance $A_{\mathrm{cond}}=P(\text{act}\mid\text{correct flag})$. The primary test is a one-sample exact binomial against a pre-registered margin $δ{=}0.10$, Holm-corrected over $12$ model$\times$dataset cells. Eleven of twelve cells reject (four models, three task families, pool $n{=}6073$). T

## Key Contributions

- Knowledge-action gap: small agents flag corrupted tool results as corrupted, then use them anyway; paired design separates verbalized trust from task continuation
- Published 2026-12-03

## Activation

when, small, tool, using, agents, flag, a, corrupted, utility-0.86
