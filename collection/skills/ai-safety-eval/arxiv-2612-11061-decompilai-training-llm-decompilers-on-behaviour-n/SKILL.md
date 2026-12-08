---
name: arxiv-2612-11061-decompilai-training-llm-decompilers-on-behaviour-n
description: 'DecompilAI: Training LLM Decompilers on Behaviour, Not Tests (arXiv: 2612.11061)'
metadata:
  {
    "arxiv_id": "2612.11061",
    "utility": 0.86,
    "title": "DecompilAI: Training LLM Decompilers on Behaviour, Not Tests",
    "authors": "Shreyas Avadhoot Gosavi",
    "url": "https://arxiv.org/abs/2612.11061v1",
    "category": "ai-safety-eval",
    "published": "2026-12-07"
  }
---

# DecompilAI: Training LLM Decompilers on Behaviour, Not Tests

**arXiv ID:** 2612.11061
**Authors:** Shreyas Avadhoot Gosavi
**URL:** https://arxiv.org/abs/2612.11061v1
**Utility Score:** 0.86
**Category:** ai-safety-eval
**Published:** 2026-12-07

## Summary

DecompilAI: training LLM decompilers on behavior not tests; 8-33% of test-passing outputs behave differently.

Abstract: Large language models (LLMs) now rewrite decompiler output into readable C, and they are trained and evaluated by whether that C compiles and passes a function's shipped tests. We show that this signal is weak: on HumanEval-Decompile, 8-33% of the outputs of five open models that pass every shipped test still behave differently from the original function on other inputs. We present DecompilAI, a test-free behaviour checker that uses no predefined or human-written test cases. It runs the original and the candidate side by side on seeded, type-aware inputs and a coverage-guided corpus, under sanitizers, and compares return values, written memory, reachable heap objects and printed output. Finding no divergence is evidence of agreement on the inputs tried, not a proof of equivalence. Comparing each of 164 functions with itself raises no false alarm, and the checker finds 41% of the injected

## Key Takeaways

- DecompilAI: training LLM decompilers on behavior not tests; 8-33% of test-passing outputs behave differently.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch ai safety eval.

## References

- arXiv: https://arxiv.org/abs/2612.11061v1
