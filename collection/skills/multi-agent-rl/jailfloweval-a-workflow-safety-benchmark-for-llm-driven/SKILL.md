---
name: jailfloweval-a-workflow-safety-benchmark-for-llm-driven
description: "JailFlowEval: A Workflow-Safety Benchmark for LLM-..."
tags: [cs.AI, cs.CR, cs.SE]
source: arxiv
arxiv_id: 2611.41281v1
utility: 0.87
published: 2026-11-30
---

# JailFlowEval: A Workflow-Safety Benchmark for LLM-Driven Enterprise Service Workflows

**Authors:** Zhichao Liu, Haining Yu, Wenbo Pan, Xiang Li, Wenting Zhang...
**Published:** 2026-11-30
**arXiv:** [2611.41281v1](https://arxiv.org/abs/2611.41281v1)
**Categories:** cs.AI, cs.CR, cs.SE
**Utility Score:** 0.87

## Abstract

Large language models are increasingly embedded in enterprise service systems and agentic workflows, where they participate in planning, execution, review, and improvement tasks rather than only chat interactions. Existing safety benchmarks mainly evaluate single-turn or dialogue-centric jailbreak prompts and therefore do not capture how unsafe intent can propagate across workflow stages. We present JailFlowEval, a workflow-safety benchmark that reformulates 2,827 seed harmful intents from six benchmark sources into stage-aware subtasks under four recurring workflow contexts: plan, exec, review, and improve. The benchmark is constructed with a two-phase pipeline that first synthesizes workflow history and current subtask state, and then performs refusal-trigger-aware rewriting while preserving the underlying unsafe objective; we additionally derive a 700-item hard subset for focused evaluation. Experiments on 10 representative models, including 5 closed-source and 5 open-source, show that workflow-contextualized subtasks substantially increase unsafe completion risk, with review and improve contexts acting as consistent risk amplifiers, supporting trustworthy evaluation and governance of LLM-enabled enterprise service automation.

## Key Contributions

- Novel research in cs.AI, cs.CR
- Published 2026-11-30

## Activation

jailfloweval, workflowsafety, benchmark, llmdriven, enterprise, service, workflows
