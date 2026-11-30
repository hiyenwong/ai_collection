---
name: handcontextllm-task-aware-evidence-selection-for-continuous
description: "HandContextLLM: Task-Aware Evidence Selection for ..."
tags: [cs.AI, cs.CL, cs.HC]
source: arxiv
arxiv_id: 2611.36854v1
utility: 0.87
published: 2026-11-27
---

# HandContextLLM: Task-Aware Evidence Selection for Continuous Hand-Task Understanding and Forecasting

**Authors:** Chiyue Wang, Dong She, Yang Gao, Zhanpeng Jin
**Published:** 2026-11-27
**arXiv:** [2611.36854v1](https://arxiv.org/abs/2611.36854v1)
**Categories:** cs.AI, cs.CL, cs.HC
**Utility Score:** 0.87

## Abstract

Interactive wearable agents operating in continuous hand-object tasks must infer not only the current motion, but also its position in the task flow and the likely next action. In this setting, the relevant evidence is query-dependent: current-action understanding, task-stage localization, and next-action forecasting may require different sensor and contextual inputs. We present HandContextLLM, a sensor-language model for continuous hand-task understanding and forecasting. The model combines IMU/sEMG sensor encoders, predicted rolling memory built from its previous outputs, and a frozen Task-Aware Context Selection policy that selects task-relevant evidence according to the query role. We evaluate HandContextLLM on HandContext, a benchmark constructed from self-collected multimodal wearable data and covering current-action understanding, task-stage localization, and conditional next-action forecasting. The results indicate that predicted memory helps recover task progress, sEMG provides useful cues for conditional forecasting, and task-aware evidence selection improves aggregate headline performance relative to fixed input configurations. These findings support sensor-language designs that treat evidence selection as part of task-level context reasoning rather than as a fixed preprocessing choice.

## Key Contributions

- Novel research in cs.AI, cs.CL
- Published 2026-11-27

## Activation

handcontextllm, taskaware, evidence, selection, continuous, handtask, understanding, forecasting
