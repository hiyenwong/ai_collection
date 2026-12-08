---
name: arxiv-2612-11588-obfuscation-as-the-next-stage-of-prompt-injections
description: 'Obfuscation as the Next Stage of Prompt Injections (arXiv: 2612.11588)'
metadata:
  {
    "arxiv_id": "2612.11588",
    "utility": 0.86,
    "title": "Obfuscation as the Next Stage of Prompt Injections",
    "authors": "Andrei Baroian, Jie Zhang, Avital Shafran, Florian Tramèr",
    "url": "https://arxiv.org/abs/2612.11588v1",
    "category": "ai-safety-eval",
    "published": "2026-12-07"
  }
---

# Obfuscation as the Next Stage of Prompt Injections

**arXiv ID:** 2612.11588
**Authors:** Andrei Baroian, Jie Zhang, Avital Shafran, Florian Tramèr
**URL:** https://arxiv.org/abs/2612.11588v1
**Utility Score:** 0.86
**Category:** ai-safety-eval
**Published:** 2026-12-07

## Summary

Dolos: obfuscated prompt injection in adversarial images; promptware will follow malware toward obfuscation.

Abstract: Prompt injection attacks are typically written in plain text, so anyone who finds one can read what it does. Malware started out the same way, but improved defenses pushed attackers toward ever more sophisticated obfuscation. We show that promptware will follow the same path. We build Dolos, an adversarial image that contains an obfuscated prompt injection targeted at an open model. The image appears benign until an attacker-chosen trigger phrase appears. The agent is then tricked into performing a malicious action, such as exfiltrating data. Compared to prior attacks, Dolos is similarly effective but significantly harder to reverse-engineer. A defender who holds the image, knows that it is malicious, and queries the targeted model recovers the payload in only 6% of cases, compared to 77-81% for prior attacks. When the model targeted by Dolos is itself unknown, the defender does no bette

## Key Takeaways

- Dolos: obfuscated prompt injection in adversarial images; promptware will follow malware toward obfuscation.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch ai safety eval.

## References

- arXiv: https://arxiv.org/abs/2612.11588v1
