---
name: same-request-another-script-opposite-verdicts-llm
description: "Same Request, Another Script, Opposite Verdicts: LLM Safety Judges on Script-Swapped Jailbreaks"
tags: [cs.AI, cs.CL]
source: arxiv
arxiv_id: 2612.05682
utility: 0.87
published: 2026-12-03
---

# Same Request, Another Script, Opposite Verdicts: LLM Safety Judges on Script-Swapped Jailbreaks

**Authors:** 
**Published:** 2026-12-03
**arXiv:** [2612.05682](https://arxiv.org/abs/2612.05682)
**Categories:** cs.AI, cs.CL
**Utility Score:** 0.87

## Abstract

Multilingual jailbreak results are scored by LLM judges and safety guards that are validated, if at all, on original-script text. We test whether those judges survive a simple re-encoding: writing an Indian-language request in another Indian alphabet. We script-swap 400 harmful jailbreaks in eight Indian languages, collect answers from five related 30B-class models, and score them with four judge configurations from three model families. With reasoning off, the setting we chose after the main judge showed its largest drops there, two judges using the same rubric disagree on the sign: a Qwen3-235B judge reports that script swap makes a distilled model 10.1 points less safe, while a Gemma-4-31B judge reports that it makes it 4.5 points safer. With reasoning on, the gap between them shrinks but persists for three of four models. Two human labellers from the author team, blind to model, condition, and judge verdicts but aware of the hypothesis, see no clear change on 100 paired Hindi answers. On answers both call safe, the Qwen judge's false unsafe flags rise from 10% to 24%, consistent with partly script-dependent over-flagging; shown the answers in their own script, as the humans saw them, the rise shrinks and its interval includes zero. The humans themselves disagree on which swapped answers are unsafe, and each swapped prompt gets a fresh answer, so part of the measured change may be real. A change in model safety under re-encoding, measured by one judge, should not be read a

## Key Contributions

- Script-swapped multilingual jailbreaks flip LLM safety-judge verdicts; two judges on one rubric disagree on sign - judge validation must cover re-encoding attacks
- Published 2026-12-03

## Activation

same, request, another, script, opposite, verdicts, llm, utility-0.87
