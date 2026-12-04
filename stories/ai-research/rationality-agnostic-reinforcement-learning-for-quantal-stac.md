---
title: "Rationality-Agnostic Reinforcement Learning for Quantal Stackelberg Equilibrium: Minimax Regret and Adaptation"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.04752"
authors: ["Weizheng Zhang"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 15
guid: "oai:arXiv.org:2612.04752v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

We study online reinforcement learning in episodic Stackelberg Markov games, where a myopic follower responds quantally to the leader's committed policy. The leader learns an unknown environment and follower response from trajectories without observing follower rewards, and rationality may be unknown and differ across steps. Under linear function approximation, we establish an $\Omega(dH^{3/2}\sqrt T)$ lower bound on expected regret even with known rationality, where $d,H,T$ denote feature dimension, horizon length, and episode count. We then develop a rationality-agnostic algorithm that requires neither rationality nor a valid upper bound as input and achieves a high-probability regret bound with the minimax-optimal leading rate $\widetilde O(dH^{3/2}\sqrt T)$ plus an explicit additive cost. For finite state spaces and fixed follower action-space size, the additive cost is polynomial in rationality and other model parameters, and polylogarithmic in $T$. To our knowledge, this is the first regret guarantee for reinforcement learning of quantal Stackelberg equilibrium with minimax-optimal dependence on $T$, $H$, and $d$. Matching finite-budget bounds identify regimes in which strategic search forces linear regret even with known rationality and environment. To isolate the additional cost of unknown rationality, we consider two complete model classes with the same known feature maps and characterize, up to logarithmic factors, each class's minimax expected regret with rationality revealed and the optimal multiplicative factor for a single rationality-agnostic learner to compete with both benchmarks. With $A$ leader actions, this factor can be $\widetilde\Theta(A^{1/3})$ at budgets $T\asymp A^{4/3}$, even with fixed feature dimension and horizon. These results show that unknown rationality can leave the leading minimax rate unchanged while imposing a quantifiable finite-budget cost.
