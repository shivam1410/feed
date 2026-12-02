---
title: "Recoverability-Constrained Reach-Avoid Reinforcement Learning (R3L)"
category: "Robotics & Engineering"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00249"
authors: ["George Nehma, Madhur Tiwari"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.00249v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

Reinforcement learning (RL) control systems have experienced tremendous success in application and problem complexity in the last few years, as such safe RL is an integral part of moving these control systems further toward real-time, trusted deployment. A state-of-the-art method for achieving trusted and theoretically guaranteed safety is Hamilton-Jacobi reachability analysis. Its application within reach-avoid (RA) games have enabled RL agents to learn recoverable sets from which the agent is able to both avoid unsafe regions, and reach the desired target region, a higher, global level of safety. RA safety however, is not immune to the unfavorable tradeoff between performance and safety as the policy behavior cannot be strictly enforced during training, like reward-based RL does. We propose to alleviate this issue by coupling constrained RL (CRL) and Hamilton-Jacobi RA safety to develop Recoverability-Constrained Reach-Avoid RL (R3L). R3L retains the high performance control of traditional RL whilst remaining within the learned recoverable set, all without the need for safety filtering. We demonstrate the ability of R3L to learn and execute a near-optimal control policy whilst reliably maintaining the superior, state space-wise notion of reach-avoid safety. R3L also takes advantage of a two-stage learning process to enhance the accuracy and efficiency of constraint satisfaction within the constrained problem. In the evaluation simulations, R3L is able to robustly achieve a success rate of 98.86% under an adversary capable of disturbances up to 20% of the maximum control authority. Furthermore, the two-stage learning procedure means that the safety value function learned in stage one is decoupled from the controller and hence, we can utilize the safety value function as a constraint within any controller design not just specifically RL.
