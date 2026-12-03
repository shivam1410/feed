---
title: "Certify the decision, not the outcome: Bayesian experimental design on search graphs"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.02877"
authors: ["Aurelien Pelissier"]
date: "Thu, 03 Dec 2026 00:00:00 -0500"
score: 12
guid: "oai:arXiv.org:2612.02877v1"
image: ""
generated: "2026-12-03T19:04:10+05:30"
---

An initial action can be optimal without its best continuation being known. Conventional Monte Carlo tree search duplicates shared continuations when unfolding graphs into trees, while naive transposition handling can compromise convergence guarantees. Bayesian optimization typically targets optimal outcomes rather than the commitments that preserve access to them. We introduce Joint Root Certification, a framework for establishing that an initial commitment retains access to an {\epsilon}-optimal outcome. An exact characterization of decision regret reveals how shared reachability changes which information must be acquired. Combined with correlated uncertainty modeling, this characterization unifies Bayesian experimental design, adaptive graph expansion, and statistical certification, determining what to measure, where to explore, and when to stop. We establish finite-sample guarantees, develop distribution-free validation robust to model misspecification, and prove an exponential separation between decision certification and outcome identification in discovery complexity. Experiments spanning synthetic graphs, protein engineering, agentic workflow optimization, and combinatorial game search demonstrate the broad applicability and efficiency of decision-directed search.
