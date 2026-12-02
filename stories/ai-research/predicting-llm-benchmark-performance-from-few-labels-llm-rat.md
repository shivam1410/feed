---
title: "Predicting LLM Benchmark Performance from Few Labels: LLM-Rated Item Difficulty and Hierarchical Shrinkage for Cold-Start Evaluation"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00540"
authors: ["Het Patel, Suki Wang, Dawon Ahn, Evangelos E. Papalexakis"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 15
guid: "oai:arXiv.org:2612.00540v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

We describe an entry to the NeurIPS 2026 Predictive AI Evaluation Competition, which asks for the probability that an AI system answers a benchmark item correctly, given the system's and the item's attributes and up to 31 outcomes revealed at test time from a benchmark never seen in training. Our predictor adds three terms in logit space: a subject prior from a small network on the subject's name embedding, an item-difficulty rating obtained by asking a language model what share of frontier models would solve the item, and three one-parameter logistic corrections fit on the revealed outcomes at benchmark, subject, and item level. On a local protocol of 13 held-out benchmarks and 819 subject-benchmark pairs the method scores a Brier ALC of 0.194 against 0.229 for a hierarchical-mean baseline. The rating is the main term that acts before any outcome is revealed, moving the budget-0 Brier score from 0.245 to 0.221, and its value is strongly domain-dependent: it is highly predictive on knowledge benchmarks and weak on most others, including agentic and multimodal tasks. The item-level correction accounts for most of the gain at large budgets but needs several evaluated subjects per benchmark. Code, trained weights, and cached ratings are released.
