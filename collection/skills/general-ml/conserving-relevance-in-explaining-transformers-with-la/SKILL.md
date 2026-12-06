---
name: conserving-relevance-in-explaining-transformers-with-la
description: "Conserving Relevance in Explaining Transformers with Layer-Wise Relevance Propagation"
tags: [cs.CV, cs.AI, cs.LG]
source: arxiv
arxiv_id: 2612.05029
utility: 0.85
published: 2026-12-03
---

# Conserving Relevance in Explaining Transformers with Layer-Wise Relevance Propagation

**Authors:** Ukyo Hayashi, Yoshimasa Tsuruoka
**Published:** 2026-12-03
**arXiv:** [2612.05029](https://arxiv.org/abs/2612.05029)
**Categories:** cs.CV, cs.AI, cs.LG
**Utility Score:** 0.85

## Abstract

Layer-wise Relevance Propagation (LRP) is widely used in computer vision to explain the predictions of neural networks: the method propagates relevance layer by layer from the output back to the input pixels while conserving the total relevance. LRP has been extended to Transformers, but no existing extension simultaneously achieves numerical stability, distributes relevance to the query and key, and conserves relevance in Transformers. We build on Attention-Aware LRP (AttnLRP), which is numerically stable and distributes relevance to the query and key but does not conserve relevance in attention, owing to linearization error and the structural bias of softmax. To satisfy all three, we extend AttnLRP with two propagation rules, each of which eliminates one of these causes. (1) Softmax-IG is a softmax propagation rule based on Integrated Gradients that eliminates linearization error; its 

## Key Contributions

- Conserving LRP extension for transformers: numerically stable, distributes relevance to query and key, and conserves total relevance
- Published 2026-12-03

## Activation

conserving, relevance, in, explaining, transformers, with, la, utility-0.85
