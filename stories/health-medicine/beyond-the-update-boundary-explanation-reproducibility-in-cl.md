---
title: "Beyond the Update Boundary: Explanation Reproducibility in Clinical Time-Series Models"
category: "Health & Medicine"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38057"
authors: ["Fatema Ferdous Tamanna, K. M. Merajul Arefin, Md Abdul Masud"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 35
guid: "oai:arXiv.org:2612.38057v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Regulators ask developers to declare in advance how clinical models will be updated; after an update, explanations should change where the data changed, not with the random seed. For a two-stream ICU model (LSTM over hourly physiology, MLP over treatment context) updated over three eras of an audited MIMIC-IV cohort, with its physiological encoder frozen (a declared update boundary) or fine-tuned, we measure agreement of Integrated-Gradients attributions between seeds of the same update. Physiological seed agreement falls monotonically with the learning rate, from Spearman $\rho$ = 0.95-0.97 at the smallest of four rates to 0.68-0.74 (frozen) and 0.42-0.53 (fine-tuned) at the largest, also at a fixed training length, while final-era AUROC varies by at most 0.02. At the largest rate, one seed's top physiological channel lies outside another's top three for 5-27% of patients. Agreement with the source model also falls; comparing it with seed agreement separates systematic drift from seed noise. Freezing raises physiological agreement mainly at larger rates but, under early stopping, lowers treatment-stream agreement; at each strategy's own five-seed-selected rate, full fine-tuning is at least as reproducible. Structure, not freezing, gives a guarantee: when the frozen stream enters the output as a separately rescaled score, its attribution ranking is preserved exactly, at a cost of at most 0.011 AUROC. We recommend reporting seed agreement for every stream alongside accuracy, declaring the learning rate and training length, and building invariance into the architecture where needed.
