---
name: sok-trust-boundaries-between-agent-commerce-protocols
description: "SoK: Trust Boundaries Between Agent Commerce Protocols and Crypto Wallets"
tags: [cs.CR, cs.AI, cs.MA]
source: arxiv
arxiv_id: 2612.03456
utility: 0.88
published: 2026-12-02
---

# SoK: Trust Boundaries Between Agent Commerce Protocols and Crypto Wallets

**Authors:** 
**Published:** 2026-12-02
**arXiv:** [2612.03456](https://arxiv.org/abs/2612.03456)
**Categories:** cs.CR, cs.AI, cs.MA
**Utility Score:** 0.88

## Abstract

When an AI agent pays on a person's behalf, commerce protocols such as Google's Agent Payments Protocol (AP2), the Agentic Commerce Protocol (ACP), Visa's Trusted Agent Protocol (TAP), and Coinbase's x402 carry the purchase approval, which names a merchant and a price. A crypto wallet then signs a stablecoin transfer, which names an address and a token amount. We ask whether any party checks that the two match before money moves. We call a payment fact, such as the payee or the amount, bound when a party with authority states it, each hand-off preserves or checks it, and it cannot change before the transfer; an audit record also needs an independent witness. A fact that fails is unbound, unobserved, stale, or unwitnessed. Across 6 protocol combinations from 41 specification and code files at exact versions, only 4 of 29 fact classifications are bound, and none of the four combinations that carry a payee address binds it. In the AP2 x402 sample, the code library drops the merchant's payee address from the user's mandate; in synthetic checks that stopped before signing, selected provider code prepared a configured address and a fixed amount instead. A prediction recorded before reading the files found that 20 of 22 further x402 scheme files leave the payee to the server. Of 201 literature and incident entries, 139 fit one of the four failures. Local tests with 4096 recipient-gate cases and 3456 model judgments show that deterministic comparison rejects mismatched recipients, wh

## Key Contributions

- SoK: agent commerce protocols (AP2/ACP/TAP/x402) leave payment facts unbound between approval and wallet signature; no party verifies merchant/amount match before transfer
- Published 2026-12-02

## Activation

sok, trust, boundaries, between, agent, commerce, protocols, utility-0.88
