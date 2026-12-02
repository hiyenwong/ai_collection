---
name: execution-bound-authorization-for-delegated-ai-agents
description: "Execution-Bound Authorization for Delegated AI Agents"
tags: [arxiv, multi-agent-rl]
source: arxiv
arxiv_id: 2612.00103
utility: 1.0
published: 2026-12-02
---

# Execution-Bound Authorization for Delegated AI Agents

**Authors:** Ali Akarma, Gohar Ali, Toqeer Ali Syed, Salman Jan, Mansur Arief
**Published:** 2026-12-02
**arXiv:** [2612.00103](https://arxiv.org/abs/2612.00103)
**Utility Score:** 1.0
**Category:** multi-agent-rl

## Abstract

An AI agent with a valid credential can still execute a call nobody approved. An injected agent keeps its identity, credential, and permission and changes only the recipient, resource, or amount. We call this an authorization-execution substitution attack and present the Execution-Bound Delegation Protocol (EBDP). Authority flows through hash-linked delegations that cannot widen scope. An authorization service (AS) outside the agent issues a single-use permit for the SHA-256 digest of one canonical call, bound to the chain, policy version, epoch, and optionally resource state. A gateway re-verifies the chain, admits only the approved call, and signs hash-chained receipts. Against an adversary controlling every agent's model, we prove under stated assumptions that a trusted gateway enforces execution binding, holder binding, scope containment, chain integrity, single use, and currency of expiry, epoch, policy, and state. A stolen AS key forfeits execution binding but not scope containment.

## Key Points

- EBDP: execution-bound delegation protocol - hash-linked delegations that cannot widen agent authority scope

## Activation

execution, bound, authorization, for, delegated, ai, agents, 2612.00103
