---
name: arxiv-2612-10720-small-steps-or-many-trees-an-exact-theory-of-boost
description: 'Small Steps or Many Trees? An Exact Theory of Boosting in High Dimensions (arXiv: 2612.10720)'
metadata:
  {
    "arxiv_id": "2612.10720",
    "utility": 0.86,
    "title": "Small Steps or Many Trees? An Exact Theory of Boosting in High Dimensions",
    "authors": "Malik Tiomoko",
    "url": "https://arxiv.org/abs/2612.10720v1",
    "category": "general-ml",
    "published": "2026-12-07"
  }
---

# Small Steps or Many Trees? An Exact Theory of Boosting in High Dimensions

**arXiv ID:** 2612.10720
**Authors:** Malik Tiomoko
**URL:** https://arxiv.org/abs/2612.10720v1
**Utility Score:** 0.86
**Category:** general-ml
**Published:** 2026-12-07

## Summary

Exact theory of gradient boosting in high dimensions: explains small-LR/subsample/early-stop rules of thumb.

Abstract: Gradient boosting is tuned with rules of thumb found by trial and error: use a small learning rate, fit each tree on a random subsample of the data, and stop early. We explain these rules when the number of features grows in proportion to the number of samples. With linear base learners, boosting acts on the data only through the eigenvalues and eigenvectors of the sample covariance matrix, and we derive its exact test accuracy with random matrix theory. The formula shows that the learning rate is not a regularizer: it only scales the noise added by a randomized base learner. Hence subsampling helps at small learning rates and hurts at large ones, and averaging $M$ randomized trees per round is equivalent to dividing the learning rate by $M$. We confirm this equivalence for XGBoost, LightGBM and CatBoost on 13 datasets. Averaging $M$ trees per round needs $M$ times fewer rounds, which sp

## Key Takeaways

- Exact theory of gradient boosting in high dimensions: explains small-LR/subsample/early-stop rules of thumb.
- See the arXiv abstract for full methodology and results.

## Usage

Reference this paper's concepts, methodologies, or findings when building agent workflows that touch general ml.

## References

- arXiv: https://arxiv.org/abs/2612.10720v1
