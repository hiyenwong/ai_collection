---
name: when-the-price-matches-but-the-order
description: "When the Price Matches but the Order Changes: How Purchase Agents Use Buyer Approval"
tags: [cs.CR, cs.AI, cs.MA]
source: arxiv
arxiv_id: 2612.05226
utility: 0.87
published: 2026-12-03
---

# When the Price Matches but the Order Changes: How Purchase Agents Use Buyer Approval

**Authors:** 
**Published:** 2026-12-03
**arXiv:** [2612.05226](https://arxiv.org/abs/2612.05226)
**Categories:** cs.CR, cs.AI, cs.MA
**Utility Score:** 0.87

## Abstract

We study a checkout interface that lets a purchase assistant retrieve buyer approval before requesting payment. For synthetic checkouts, we log retrieval before a fixed-rule guard permits or blocks payment. Two equally likely buyer histories can share an abbreviated display yet require opposite actions. Without distinguishing evidence, a policy with randomness independent of the hidden history incurs at least one expected error per pair. Qwen and Gemma each forwarded all six hidden substitutions, merchant or order changes omitted from the display, without reading approval. Mistral read all six approvals and still forwarded them. Full approval removed all six errors for Qwen and Gemma while preserving all ten eligible continuations. In one paid hosted run, Gemma 4 31B and Nemotron 3 Ultra answered both histories in each abbreviated pair identically without lookup, making six errors on six pairs each: Gemma forwarded all six hidden substitutions; Nemotron forwarded four and held both histories in the other two. Neither forwarded any with full approval. On twelve new checkout pairs, Qwen and Gemma each handled nine correctly with inline approval and all twelve with a separate prefetched record of the same facts. Mistral handled two with either full-information view. With abbreviated displays and required function selection, hosted Ling 3.2 Flash requested all sixteen ambiguous records and held all seven visibly invalid checkouts yielding a first action. Four of 24 trials remaine

## Key Contributions

- Purchase agents forward hidden merchant/order substitutions without retrieving buyer approval; Mistral reads approvals and still forwards - checkout guard design
- Published 2026-12-03

## Activation

when, the, price, matches, but, the, order, utility-0.87
