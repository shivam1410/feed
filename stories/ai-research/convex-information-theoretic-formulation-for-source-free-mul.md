---
title: "Convex Information-Theoretic Formulation for Source-Free Multiple-Source Domain Adaptation"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.35825"
authors: ["Noga Zemer, Yishay Mansour, Shai Fine"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.35825v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

We introduce XI-FORM, a convex and globally solvable framework for source-free multiple-source domain adaptation. We study the classical mixture-adaptation setting in which the target distribution is an unknown convex mixture of source domains, while only fixed pretrained source experts and aggregate source-level information are available; source training data and target labels are not. Although distribution-weighted hypotheses possess strong theoretical guarantees, existing constructive methods rely on non-convex optimization and provide only stationary-point guarantees. We reinterpret the problem as a constrained channel-capacity problem and derive convex programs that jointly learn global source weights and instance-level expert responsibilities under source-risk constraints. The resulting solutions are globally optimal, keep all source experts fixed, and admit explicit optimality conditions and a posteriori risk certificates. Experiments on controlled source-mixture targets demonstrate consistent improvements over the closest non-convex distribution-weighted baseline and performance approaching an oracle with knowledge of the true target mixture.
