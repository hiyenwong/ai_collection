---
name: overreach-permitted-mcp-tool-calls-that-reach
description: "OverReach: Permitted MCP Tool Calls That Reach Beyond the Grant"
tags: [cs.CR, cs.AI, cs.SE]
source: arxiv
arxiv_id: 2612.04826
utility: 0.86
published: 2026-12-03
---

# OverReach: Permitted MCP Tool Calls That Reach Beyond the Grant

**Authors:** Nguyen Tran Thanh Lam
**Published:** 2026-12-03
**arXiv:** [2612.04826](https://arxiv.org/abs/2612.04826)
**Categories:** cs.CR, cs.AI, cs.SE
**Utility Score:** 0.86

## Abstract

AI agents reach issue trackers and other multi-user systems through Model Context Protocol (MCP) servers, and operators restrict them with gateways that check each tool call, by its name and arguments, against a least-privilege policy. The backend, however, resolves related objects: a permitted read of one issue can return the issue that blocks it, and a permitted comment can append a cross-reference to another issue. We call such a permitted call an over-reach. We present OverReach, a method for measuring what a permitted call returns or changes: policy authors do not see the test cases, benign and violating calls are compared at the policy decision point, and a database oracle decides the outcome. Behind ToolHive and agentgateway, blind policies permitted over-reach on four backends: two issue trackers, a wiki and a calendar. On Gitea, reads delivered another user's private issue in 10

## Key Contributions

- OverReach: permitted MCP tool calls return or mutate objects beyond the grant via backend resolution; measurement method with benign-looking test cases policy authors never see
- Published 2026-12-03

## Activation

overreach, permitted, mcp, tool, calls, that, reach, utility-0.86
