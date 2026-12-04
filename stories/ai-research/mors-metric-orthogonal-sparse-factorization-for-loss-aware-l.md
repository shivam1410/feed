---
title: "MORS: Metric-ORthogonal Sparse Factorization for Loss-Aware LLM Compression"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.04379"
authors: ["Denis Makhov, Magauiya Zhussip, Stamatis Lefkimmiatis"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 40
guid: "oai:arXiv.org:2612.04379v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

Sparse dictionary learning has shown advantages over SVD-based compression by providing a more flexible weight representation, yet loss-aware formulations have remained largely confined to low-rank methods. We introduce $\mathbf{MORS}$, a loss-aware sparse dictionary learning framework that incorporates second-order information from a Kronecker-factored empirical Fisher approximation into both the factorization objective and compression allocation. MORS optimizes the factorization directly in the original weight domain while constraining the dictionary to be orthogonal under the activation-side curvature metric. The general formulation supports full output-side curvature, while a diagonal surrogate decouples sparse support selection and admits efficient closed-form updates. Across diverse model families and compression ratios, MORS consistently outperforms strong SVD-based baselines, establishing loss-aware sparse dictionary compression as a competitive alternative to low-rank factorization.
