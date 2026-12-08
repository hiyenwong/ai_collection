---
name: arxiv-2612-10809-when-failures-are-treated-as-successes-a-contract
description: 'When Failures Are Treated as Successes: A Contract-Guided Study of Agent Integrations (arXiv: 2612.10809)'
metadata:
  {
    "arxiv_id": "2612.10809",
    "utility": 0.91,
    "title": "When Failures Are Treated as Successes: A Contract-Guided Study of Agent Integrations",
    "authors": "Tairan Dan",
    "url": "https://arxiv.org/abs/2612.10809v1",
    "category": "ai-agents",
    "published": "2026-12-07"
  }
---

# When Failures Are Treated as Successes: A Contract-Guided Study of Agent Integrations

**arXiv ID:** 2612.10809
**Authors:** Tairan Dan
**URL:** https://arxiv.org/abs/2612.10809v1
**Utility Score:** 0.91
**Category:** ai-agents
**Published:** 2026-12-07

## Summary

Contract-guided study: agent frameworks treat failed tool results as successes across 9 conversion paths in 5 open-source implementations.

Abstract: When an agent framework converts a failed tool result between protocol and runtime formats, the converted object can keep its error text while the host framework treats the call as successful. Across nine conversion paths in five open-source implementations (Microsoft Agent Framework Python and Go, Google ADK, LlamaIndex, and BeeAI TypeScript), we combine contract analysis with three matched executions: a failed tool call through the original converter, the same failure routed through the host's error channel, and a successful control. Targeted converter edits and public-API reruns isolate the resulting effects on outgoing requests and runtime policies. In MAF Python, two adjacent serializers independently drop failure status: fixing only the first restores the wire error while leaving the outgoing Bedrock request marked successful, and an empty error string survives both fixed serialize

## Key Takeaways

- Contract-guided study: agent frameworks treat failed tool results as successes across 9 conversion paths in 5 open-source implementations.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch ai agents.

## References

- arXiv: https://arxiv.org/abs/2612.10809v1
