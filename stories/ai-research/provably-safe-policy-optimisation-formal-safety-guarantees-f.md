---
title: "Provably Safe Policy Optimisation: Formal Safety Guarantees for Greedy Policy Deployment without Test-Time Shielding"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38014"
authors: ["Maksim Anisimov, Matthew Wicker, Francesco Belardinelli"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 40
guid: "oai:arXiv.org:2612.38014v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

In safety-critical tasks, reinforcement learning (RL) agents must achieve a trade-off between reward maximisation and safety at test time. Lagrangian and constrained policy optimisation approaches are aimed at solving this problem but do not provide a formal guarantee of safe deployment. Shielding methods override the policy's unsafe action proposals at exploration and deployment and provide a provable safety guarantee. The learned policy itself may be unsafe, so shielding is essential at test time and incurs the cost of extra latency. We introduce Provably Safe Policy Optimisation (PSPO), a framework that provides a formal guarantee that the learned policy is safe at greedy deployment without test-time shielding. The method uses a shield only during training in order to guarantee safe exploration and safe policy updates. The core idea of PSPO is to internalise the shield in the policy parameters, which in turn provides a safety certificate for the policy. Across six safe RL benchmarks, PSPO is the only method that does not rely on a test-time shield while providing a formal safety guarantee and competitive total reward. Also, our method provides lower test-time latency than shielding methods since it does not rely on a shield during deployment.
