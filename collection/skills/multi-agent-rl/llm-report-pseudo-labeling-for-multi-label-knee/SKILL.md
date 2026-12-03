---
name: llm-report-pseudo-labeling-for-multi-label-knee
description: "LLM Report Pseudo-Labeling for Multi-Label Knee MR..."
tags: [eess.IV, cs.CV, cs.LG]
source: arxiv
arxiv_id: 2612.03312v1
utility: 0.9
published: 2026-12-02
---

# LLM Report Pseudo-Labeling for Multi-Label Knee MRI Classification: Shared Errors, Bounded Student Gains, and Evaluation Pitfalls

**Authors:** Sanghyeok Park, Hyekyo Jeong, Seungchan Baek, Kanghoun Lee, Eunchan Hwang...
**Published:** 2026-12-02
**arXiv:** [2612.03312v1](https://arxiv.org/abs/2612.03312v1)
**Categories:** eess.IV, cs.CV, cs.LG
**Utility Score:** 0.9

## Abstract

Free-text radiology reports offer cheap supervision for imaging models, and LLMs make extraction easy to scale. We retrospectively audit whether stronger or more elaborate report labelers improve image models in the RSNA 2026 Knee Abnormality Detection challenge (4,407 knee MRI studies, 12 findings, 58 image-adjudicated studies [GT58], no test reports), plus prospective prompt-ablation, teacher-control and multi-fold replications. Because GT58 is small, reused and participates in V4 validation epoch selection, and records span three pipelines (DINOv2, RadImageNet, CoAtNet) without an unseen holdout, we report bounded evidence rather than a general law. First, six GT-blind LLM configurations reached 82.2% to 83.8% accuracy (binary macro AUC 0.800 to 0.825) on GT58, with 92/696 cells (13.2%) wrong for all six; local 4-bit Qwen3.8-27B matched proprietary models, and verifier/agentic wrappers did not cut errors (McNemar p > 0.6). Semantic-status logs and a three-arm prompt ablation (DeepSeek-V4.1-Flash-1017) showed contrasting responses: excluding small effusions cut Effusion FPs 16 to 1 (AUC 0.652 to 0.807) while raising FNs 0 to 12 (accuracy p = 0.70), and an ordinal {0,1,2} schema exposed 37/58 intermediate cases and lifted macro AUC 0.812 to 0.843 while Synovitis stayed flat (0.676 vs. 0.680). Second, in a 7-arm x 3-seed DINOv2 matrix (21 runs), teacher soft AUC spanned 0.0037 (0.8883 to 0.8920; n = 7, rho = -0.41, p = 0.39); 3-source temperature matching reached 54% of combi

## Key Contributions

- Novel research in eess.IV, cs.CV
- Published 2026-12-02

## Activation

report, pseudolabeling, multilabel, knee, classification, shared, errors, bounded, student, gains
