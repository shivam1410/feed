---
title: "Learning When to Stop: A Convergence-Predictor Cascade with Cold-Start Exits for Industrial Active Learning"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.37991"
authors: ["Akshay Koul, Sugumar Murugesan, Xiaoyu Chu, Prithvi Sen"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.37991v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Industrial text-classification fleets are built and maintained through an active-learning loop that solicits human labels until a stopping rule declares the model converged. The deployed rule, a windowed entropy-stability rule, cannot fire until several labeling iterations have elapsed, so every session pays a fixed labeling cost even when the model is stable from the outset. We replace this rule with a learned per-iteration convergence predictor, trained offline on logged sessions with hindsight pseudo-labels, combined with a survival-style evidence accumulator and a plateau fallback. The resulting three-stage cascade can stop at any iteration, including iteration 0, and is strictly additive: in deployment it can only stop a session earlier than the existing rule, never later. Evaluated retrospectively on 351 logged sessions, the cascade cuts per-session human labeling effort by an expected 66% while keeping both false-stop risk and downstream-metric risk within tolerance, and it makes cold-start exits that no windowed rule can make. In an incremental deployment in our classifier-authoring pipeline, covering more than 100 classifiers so far, the cascade has reduced labeling effort by 79%.
