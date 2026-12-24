---
title: "Game-Theoretic Federated Aggregation for 6G Edge Intelligence Under Byzantine Attacks"
category: "Cyber Security"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38202"
authors: ["Farhan Hamid, Nicol\\`o Michelusi"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.38202v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

In this paper, we study Byzantine model-poisoning attacks in federated learning for 6G edge intelligence, where participating nodes may differ in trustworthiness. A fixed aggregation rule gives the attacker a predictable target, while a fixed attack can be countered by a tailored aggregation rule. We model this interaction as a finite zero-sum game. The defender can randomize among Krum-family aggregation rules, and the attacker can randomize among poisoning mechanisms. We estimate the game's payoffs through federated learning simulations, compute equilibrium strategies by linear programming, and evaluate their round-by-round use in sequential replay. Experiments with heterogeneous client data show that the equilibrium defense achieves higher terminal validation accuracy than Krum across all tested settings and than iterative Multi-Krum in most settings, with each fixed baseline evaluated against its most damaging tested attack. The advantage over iterative Multi-Krum grows as more clients become Byzantine and is especially pronounced when each client trains on a single class.
