---
title: "Using Action-Conditioned Lookahead in a Learned Game Policy: A Tank Trouble Case Study"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.37965"
authors: ["Weiyi Jiang"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2611.37965v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Short-horizon simulation can provide a game policy with action-dependent predictions, but those predictions can enter the policy in different ways. We study three routes: reading lookahead scores as neural inputs, adding them to action logits, and using them only as auxiliary training targets. In Tank Trouble, we evaluate these routes in Hybrid, an augmented PPO actor-critic, against a heuristic opponent and an MPC opponent. The variants continue from a common pretrained checkpoint with matched interaction budgets. Across three continuation seeds, shared actor-critic access to the scores yields the largest observed improvement over the no-dodge baseline. Additional scalar logit biases have smaller, uncertain gains. A training-only supervision implementation also has three completed runs, but does not recover the input route's performance. Same-state interventions reveal limited immediate sensitivity to the direct bias in an exploratory state bank. We distinguish online lookahead requirements from measured deployment speedups: no matched end-to-end latency ranking is established here. This case study illustrates why access to a useful signal, its immediate influence on decisions, and its task benefit should be assessed separately.
