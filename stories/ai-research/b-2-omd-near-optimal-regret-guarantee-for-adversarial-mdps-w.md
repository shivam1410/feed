---
title: "B$^2$OMD: Near-Optimal Regret Guarantee for Adversarial MDPs with Unknown Transitions and Bandit Feedback"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38473"
authors: ["Mengxiao Zhang"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 15
guid: "oai:arXiv.org:2611.38473v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

We study episodic adversarial Markov decision processes with unknown transitions and bandit feedback. The learner interacts for $T$ episodes with a layered MDP of horizon $L$, a total of $X$ states across all layers, and $A$ actions at each decision state. Several works have studied this problem. However, a gap remains between their regret bounds and the $\Omega(L\sqrt{XAT})$ lower bound [Jin et al., 2018, Domingues et al., 2021]. In this paper, we propose Bias-Injected Block Occupancy Mirror Descent (B$^2$OMD), an efficient algorithm that achieves $\widetilde{\mathcal{O}}(L\sqrt{XAT})$ expected regret. To our knowledge, this is the first efficient algorithm that matches the lower bound up to logarithmic factors. Our algorithm builds on UOB-REPS proposed by Jin et al. [2020] with several additional technical components, including a bias injected into the loss estimate through a value estimate, a block-wise update that holds the policy fixed over several episodes, and a hybrid regularizer that controls the stability of the resulting mirror descent update.
