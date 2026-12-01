---
name: t-lens-explainable-tool-call-withholding-beyond-uncertainty
description: "T-Lens: Explainable Tool-Call Withholding Beyond U..."
tags: [cs.CL, cs.AI, cs.LG]
source: arxiv
arxiv_id: 2611.41747v1
utility: 0.85
published: 2026-11-30
---

# T-Lens: Explainable Tool-Call Withholding Beyond Uncertainty

**Authors:** Carlo Malagnino, Xiaoyu Liang, Aliai Eusebi, Virginia Ceccatelli, Tobias Braun...
**Published:** 2026-11-30
**arXiv:** [2611.41747v1](https://arxiv.org/abs/2611.41747v1)
**Categories:** cs.CL, cs.AI, cs.LG
**Utility Score:** 0.85

## Abstract

Large language models (LLMs) increasingly act through tools, enabling them to retrieve information and interact with external systems. Reliable tool use requires LLMs to recognize when none of the available tools can serve a request, yet models often make calls even in such situations. A natural safeguard is to withhold calls based on uncertainty estimates. However, on the Berkeley Function-Calling Leaderboard (BFCL), a widely used tool-calling benchmark, uncertainty alone is insufficient to prevent many inappropriate calls. We show that a model's hidden state carries a complementary signal: whether the available tools apply to the request. We introduce T-Lens, a label- and training-free method that withholds inappropriate tool calls before they run. It reads two signals from the model's hidden state: uncertainty, using U-Space directions, and applicability, using concepts such as necessity and compatibility recovered from the model's vocabulary. It combines these with output entropy to decide whether to withhold the call. On BFCL, T-Lens stops 52% of inappropriate calls at a 5% false positive rate, compared with at most 37% for label-free baselines at the same rate. The advantage carries over to RelyToolBench and MetaTool: using the same directions, T-Lens prevents 55% and 17% of inappropriate calls, respectively, compared with at most 23% and 13% for baselines requiring no extra model calls.

## Key Contributions

- Novel research in cs.CL, cs.AI
- Published 2026-11-30

## Activation

tlens, explainable, toolcall, withholding, beyond, uncertainty
