---
name: arxiv-2612-11027-when-does-sgd-learn-a-single-neuron-beyond-gaussia
description: 'When Does SGD Learn a Single Neuron beyond Gaussian Inputs? (arXiv: 2612.11027)'
metadata:
  {
    "arxiv_id": "2612.11027",
    "utility": 0.86,
    "title": "When Does SGD Learn a Single Neuron beyond Gaussian Inputs?",
    "authors": "Robin Young",
    "url": "https://arxiv.org/abs/2612.11027v1",
    "category": "general-ml",
    "published": "2026-12-07"
  }
---

# When Does SGD Learn a Single Neuron beyond Gaussian Inputs?

**arXiv ID:** 2612.11027
**Authors:** Robin Young
**URL:** https://arxiv.org/abs/2612.11027v1
**Utility Score:** 0.86
**Category:** general-ml
**Published:** 2026-12-07

## Summary

SGD learns a single neuron at Gaussian rate beyond Gaussian inputs when target direction spreads across coordinates.

Abstract: Much of the theory of how stochastic gradient descent (SGD) learns features assumes Gaussian inputs, under which online SGD learns a single neuron from a number of samples near-linear in the dimension. Does this guarantee survive when the input coordinates are independent but not Gaussian? We show that SGD still learns at the Gaussian rate when the target direction is spread across coordinates, and under symmetric distributions for every target with small $\ell_4$ norm. The analysis combines a componentwise Stein identity, which cancels the leading non-Gaussian dependence between orthogonal projections, with a bound showing that SGD iterates stay spread out over the time scale learning requires, a property conjectured in prior work. For sparse targets the guarantee can fail, for example with Rademacher inputs, where a smooth, strictly increasing activation pushes spherical SGD away from 

## Key Takeaways

- SGD learns a single neuron at Gaussian rate beyond Gaussian inputs when target direction spreads across coordinates.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch general ml.

## References

- arXiv: https://arxiv.org/abs/2612.11027v1
