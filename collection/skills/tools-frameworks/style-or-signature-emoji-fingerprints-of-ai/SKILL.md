---
name: style-or-signature-emoji-fingerprints-of-ai
description: "Style or Signature? Emoji Fingerprints of AI Coding Agents in Pull Requests"
tags: [cs.AI, cs.CL, cs.SE]
source: arxiv
arxiv_id: 2612.06172
utility: 0.85
published: 2026-12-03
---

# Style or Signature? Emoji Fingerprints of AI Coding Agents in Pull Requests

**Authors:** 
**Published:** 2026-12-03
**arXiv:** [2612.06172](https://arxiv.org/abs/2612.06172)
**Categories:** cs.AI, cs.CL, cs.SE
**Utility Score:** 0.85

## Abstract

AI coding agents now open millions of pull requests (PRs) on GitHub, and their descriptions often contain emoji. If each agent uses emoji in its own way, emoji could act as a fingerprint that reveals which agent wrote a PR. However, many of these emoji come from templates: footers, title prefixes and other text that the tool or its configuration adds to many PRs, rather than text the agent writes for that PR. A fingerprint built on templates would reflect the tool's signature, not the agent's style. We examine this distinction on AIDev, a corpus of 7.69M PRs from six AI coding agents, using a strict detector of Unicode emoji and GitHub shortcodes (ASCII emoticons excluded) and a frequency-based filter that separates template text from composed text. Of all PRs, 41% contain an emoji, but only 8.4% still do once templates are removed: about four in five emoji-bearing PRs contain template emoji only. Title templates matter most for Google's Jules, whose titles often open with a fixed emoji persona prefix. The emoji that agents do compose still differ across agents in density, position and range, and on their own identify the agent well above chance in repositories unseen during training (macro-F1 0.62 vs. 0.17 for chance). The emoji fingerprint of AI coding agents is therefore mostly signature, but an agent-specific style remains. Studies that use PR text to describe or identify agents should remove templates first, since templates inflate the differences between agents.

## Key Contributions

- Emoji fingerprints attribute PRs to specific coding agents on the 7.69M-PR AIDev corpus; distinguishes template signatures from agent-written style
- Published 2026-12-03

## Activation

style, or, signature, emoji, fingerprints, of, ai, utility-0.85
