---
title: "Safe Multi-Agent Spacecraft Docking with Control Barrier Functions and Reinforcement Learning"
category: "Robotics & Engineering"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00011"
authors: ["Selim Olgu Pilav"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 40
guid: "oai:arXiv.org:2612.00011v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

Multi-agent reinforcement learning (MARL) with centralised training and decentralised execution (CTDE) can synthesise decentralised policies feasible for on-board execution. We investigate whether control barrier functions (CBFs) can be used with communication-constrained MARL during training and deployment to enforce safety while preserving the performance of the learned policies. A six-degree-of-freedom (6-DOF) multi-agent docking environment is developed using the Clohessy-Wiltshire relative-orbit dynamics equations and quaternion attitude kinematics. A proof-of-concept formulation is considered, where nine 6U CubeSat-sized chasers must simultaneously dock at a planar-faced target whose docking ports are spaced 1.1 m apart. The work extends single-agent Proximal Policy Optimisation (PPO) docking to the multi-agent setting using Multi-Agent PPO (MAPPO) with full attitude motion. Each agent's learned policy observes only its own state and the state of its two nearest neighbours. The learned policy is combined with a quadratic-programming safety filter that minimally modifies the commands to enforce inter-agent separation, a range-dependent approach-speed limit and a target keep-out volume. Over 5000 Monte Carlo episodes across five seeds, the system achieves a 99.54% all-agents-docked success rate at a 4 cm position and $2^\circ$ attitude capture gate, with zero inter-agent and target contacts, at a per-agent $\Delta v$ cost 127% higher than a collision-agnostic linear-quadratic regulator (LQR) reference trajectory, which includes the cost of collision-avoidance manoeuvres. When the same reference LQR is evaluated with the safety filter, the fleet deadlocks. A policy trained without the CBF filter does not advance past the easiest curriculum gate of 0.15 m in 25 million frames, and achieves 0.10% success when the filter is implemented during evaluation.
