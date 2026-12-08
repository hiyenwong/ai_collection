---
name: arxiv-2612-11630-certified-training-removes-low-weight-failures-of
description: 'Certified Training Removes Low-Weight Failures of Neural Quantum Error Correction Decoders (arXiv: 2612.11630)'
metadata:
  {
    "arxiv_id": "2612.11630",
    "utility": 0.89,
    "title": "Certified Training Removes Low-Weight Failures of Neural Quantum Error Correction Decoders",
    "authors": "Kazi Mahathir Rahman, Kazi Yeasir Arafat",
    "url": "https://arxiv.org/abs/2612.11630v1",
    "category": "quantum",
    "published": "2026-12-07"
  }
---

# Certified Training Removes Low-Weight Failures of Neural Quantum Error Correction Decoders

**arXiv ID:** 2612.11630
**Authors:** Kazi Mahathir Rahman, Kazi Yeasir Arafat
**URL:** https://arxiv.org/abs/2612.11630v1
**Utility Score:** 0.89
**Category:** quantum
**Published:** 2026-12-07

## Summary

Certified training removes low-weight failures of neural QEC decoders: exact fault enumeration vs average error rates.

Abstract: A surface code of distance d promises to correct every set of up to t = floor((d-1)/2) faults, which is why its logical error rate falls like p^(t+1). Neural decoders are judged by average error rates, which cannot show whether they keep this promise. We check it exactly: counting a fault as one mechanism of the circuit's detector error model, we enumerate every set of one and two faults. Under circuit-level noise, the graph neural network (GNN) decoders of Lange et al. fail on 27 of 1.4 million fault pairs at d=5 and on 8 of 18.1 million at d=7, and NVIDIA's pre-decoders fail on hundreds of pairs at d=5. In direct stratified simulation, this makes the d=7 GNN worse than matching below p ~ 2.4x10^-4, about four times below the noise of today's hardware, so the requirement is forward-looking. Attacks miss such failures: on the d=5 GNN, the best of seven searches finds 81% of the failing p

## Key Takeaways

- Certified training removes low-weight failures of neural QEC decoders: exact fault enumeration vs average error rates.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch quantum.

## References

- arXiv: https://arxiv.org/abs/2612.11630v1
