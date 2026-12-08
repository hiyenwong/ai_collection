---
name: arxiv-2612-11196-salt-fail-fast-session-admission-for-prefix-cached
description: 'SALT: Fail-Fast Session Admission for Prefix-Cached LLM Serving under Overload (arXiv: 2612.11196)'
metadata:
  {
    "arxiv_id": "2612.11196",
    "utility": 0.9,
    "title": "SALT: Fail-Fast Session Admission for Prefix-Cached LLM Serving under Overload",
    "authors": "Jie Dai, Meng Hao, Weizhe Zhang, Jiaxi Li, Hongwei Yang...",
    "url": "https://arxiv.org/abs/2612.11196v1",
    "category": "deployment-optimization",
    "published": "2026-12-07"
  }
---

# SALT: Fail-Fast Session Admission for Prefix-Cached LLM Serving under Overload

**arXiv ID:** 2612.11196
**Authors:** Jie Dai, Meng Hao, Weizhe Zhang, Jiaxi Li, Hongwei Yang...
**URL:** https://arxiv.org/abs/2612.11196v1
**Utility Score:** 0.90
**Category:** deployment-optimization
**Published:** 2026-12-07

## Summary

SALT: fail-fast session admission for prefix-cached LLM serving under overload; prevents vLLM metastability collapse.

Abstract: Supercomputing centers and GPU clusters now operate LLM inference services for thousands of users, and agentic applications send them long, multi-turn sessions. Prefix caching makes these sessions cheap but forces a node's GPU memory to hold both the running requests and the cache that accelerates them. This coupling makes a serving node metastable: a short overload can collapse vLLM, leaving cache hits and goodput at zero long after the load subsides. Capping the active sessions prevents the collapse, but existing session-level controllers park the sessions they cannot admit. We show in a queueing model that parking turns a transient overload into a lasting backlog, whereas rejecting excess sessions at their first request confines its after-effect to the sessions already admitted. We present SALT (Session Admission via Life Tables), a session-level admission control scheme for unmodifie

## Key Takeaways

- SALT: fail-fast session admission for prefix-cached LLM serving under overload; prevents vLLM metastability collapse.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch deployment optimization.

## References

- arXiv: https://arxiv.org/abs/2612.11196v1
