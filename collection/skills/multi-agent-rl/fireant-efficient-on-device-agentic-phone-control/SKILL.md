---
name: fireant-efficient-on-device-agentic-phone-control
description: "FireAnt: Efficient on-device agentic phone control"
tags: [cs.AI]
source: arxiv
arxiv_id: 2612.06285
utility: 0.86
published: 2026-12-03
---

# FireAnt: Efficient on-device agentic phone control

**Authors:** 
**Published:** 2026-12-03
**arXiv:** [2612.06285](https://arxiv.org/abs/2612.06285)
**Categories:** cs.AI
**Utility Score:** 0.86

## Abstract

Most work on autonomous phone control treats efficiency as a question of agent design alone: shrink or speed up the policy while leaving the environment it acts in - almost always a real, GUI-first application, driven through screenshots and a vision-language backbone - untouched. This default is not incidental: public benchmarks that control include the controlling of real apps don't offer workarounds when those apps only expose GUI as interfacing option. As a result, the strongest available agents for that interface are large vision-language models (LVMs). Attempts at increasing system efficiency start from LVMs as starting point, rather than as a property of the system as a whole. We argue efficiency is instead an end-to-end property of the environment and the agent together, and should be designed for jointly from the outset. We instantiate this view with an API-first framework for agentic phone control, called FireAnt: target applications are mocked as lightweight FastAPI servers rather than full GUI stacks, giving a cheap, scalable substrate for data generation and training; the agent plans and acts exclusively over these structured APIs, never over pixels; and a Portable Action Layer reconciles the interface differences between this mocked training-time environment and the real, on-device target environment, so the same policy deploys to either without retraining. Our harness is also flexible and enables different common agentic functionalities (like context management

## Key Contributions

- FireAnt treats phone-agent efficiency as a system property, restructuring the GUI-first environment instead of only shrinking the VLM policy for on-device control
- Published 2026-12-03

## Activation

fireant, efficient, on, device, agentic, phone, control, utility-0.86
