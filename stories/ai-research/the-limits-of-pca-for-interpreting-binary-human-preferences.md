---
title: "The Limits of PCA for Interpreting Binary Human Preferences"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38089"
authors: ["Carl-Leander Henneking"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 35
guid: "oai:arXiv.org:2612.38089v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Binary preference labels reveal which response won, but not why. We test whether applying principal component analysis (PCA) to representation differences of two reward models identifies human preference factors such as clarity or safety. Reproducing Decomposed Reward Models, we find that weighting top PCA components from a few labeled response pairs improves prediction on the Reasonable Preference Reversal dataset, but flipping or randomizing which response won barely changes the principal components. In a synthetic setting, PCA recovers the subspace spanned by known factors but mixes individual factors when they have similar variance or correlate. On real preference data, the same principal component best predicts most factors. Even supervised predictors combining multiple components fail when factor labels disagree, and single-factor response rewrites shift predictions for other factors, too. Our results show that PCA helps predict human preferences, but identifying distinct preference factors requires explicit factor supervision beyond binary comparisons.
