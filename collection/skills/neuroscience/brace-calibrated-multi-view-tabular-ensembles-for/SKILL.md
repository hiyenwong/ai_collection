---
name: brace-calibrated-multi-view-tabular-ensembles-for
description: "BRACE: Calibrated Multi-View Tabular Ensembles for..."
tags: [cs.LG, cs.SI]
source: arxiv
arxiv_id: 2611.37669v1
utility: 1.0
published: 2026-11-27
---

# BRACE: Calibrated Multi-View Tabular Ensembles for Interbank Credit Rating and Graph Anomaly Detection

**Authors:** Zihe Wei, Zilong Yang, Sheng Xiang
**Published:** 2026-11-27
**arXiv:** [2611.37669v1](https://arxiv.org/abs/2611.37669v1)
**Categories:** cs.LG, cs.SI
**Utility Score:** 1.0

## Abstract

Risk assessment on networked entities is essential for credit rating and graph anomaly detection. Traditional tabular approaches focus on isolated node features, overlooking historical transitions and relational context. Graph-based techniques, particularly Graph Neural Networks (GNNs), advance node-level modeling using relational information. However, in real-world benchmarks, topologies span reconstructed bank exposures and heterophilous, disconnected anomaly graphs under shifting priors. Existing GNN and graph-flattening methods, though effective in some scenarios, struggle to separate informative edges from noise. To address these challenges, we propose a novel framework, Bank Rating with Calibrated Ensembles (BRACE), decoupling views from calibrated decisions. Specifically, our approach pairs tabular foundation priors with convex log-score pooling under uncertain graph quality. Banking panels are first converted into ego and historical-transition views, whereas static anomaly graphs form ego, relational, and deflated Beta wavelet views in \emph{BRACE-Ultra}. Then we cross-fit tabular foundation models, plus cutoff-realigned historical heads on panels, gating views via KKT-certified log-score pooling. Furthermore, bias-corrected temperature scaling, panel MAP-EM, and F1-aligned decoding calibrate imbalanced decisions. Experiments on interbank rating and four anomaly graphs demonstrate that our approach outperforms state-of-the-art models. Additionally, U.S.\ Call Report t

## Key Contributions

- Novel research in cs.LG, cs.SI
- Published 2026-11-27

## Activation

brace, calibrated, multiview, tabular, ensembles, interbank, credit, rating, graph, anomaly
