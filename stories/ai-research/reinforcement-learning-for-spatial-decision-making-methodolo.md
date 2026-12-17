---
title: "Reinforcement Learning for Spatial Decision Making: Methodological Gaps in GIScience and a Research Agenda"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25789"
authors: ["Ebenezer Afrifa-Yamoah, Stephen Bradshaw, Yaw Kwaafo Awuah-Mensah, Bright Wiredu Nuakoh, Wei Hong Tan, Wallelgn Melese Tema, Francky Fouedjio, Emet Arya"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2612.25789v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Reinforcement learning (RL) is increasingly used for spatial decision-making, including navigation, coordination, sensor placement, and resource allocation, but evaluation practices remain underdeveloped. This scoping review synthesises spatial RL research across computer science, robotics, ecology, conservation, water management, forestry, transportation, and GIScience within a common Markov decision process framework. We identify six methodological gaps: spatial state representation, reward specification, evaluation under geographic distribution shift, safety-aware deployment, cross-geography generalisation, and simulation-to-reality transfer. Four small, reproducible simulations (30 independent seeds each) illustrate these gaps; they are didactic and do not rank methods. In one, with the learning algorithm fixed, adding the other agent's position to the state increased two-agent success in a one-lane corridor from 0% to 97%; in another, policies that solved all training configurations of a moving-obstacle task failed partly or completely on held-out rows, depending on state representation. To address the gaps, we propose encoder benchmarks, reward-ablation reporting, a six-step held-out geography protocol, a practitioner flowchart, and a three-level safety maturity framework.
