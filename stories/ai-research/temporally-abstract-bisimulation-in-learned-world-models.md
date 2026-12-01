---
title: "Temporally Abstract Bisimulation in Learned World Models"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38427"
authors: ["William Huang, Benjamin Freed, Howie Choset"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2611.38427v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Agents capable of building temporally abstract representations of their environment through skills have been shown to perform better when planning over extended time horizons. Similarly, agents that filter high-dimensional observations into control-relevant state abstractions can plan more efficiently by discarding distracting information. Existing methods have largely explored both forms of abstraction in isolation. We discover that there exists a synergistic relationship between the two: when an agent plans over skills, a more aggressive state abstraction is possible because the skills can absorb lower-level control details so the planner's state does not need to encode them. We formalize this relationship with a temporally abstract bisimulation (TAB), a bisimulation on the skill-induced semi-MDP. Under this framework, we prove that temporal abstraction and state abstraction are synergistic, where composing skills can reduce the information required in the abstract state. Furthermore, we introduce a variational objective whose optima induce a TAB while jointly learning abstract states, skills, and a temporally and state-abstracted world model. On offline navigation benchmarks from D4RL, we show that the information the planner's abstract state must carry decreases as skill length is increased because low-level body state details are discarded. On OGBench navigation and manipulation benchmarks, our method plans directly over the learned abstract states and skills using sparse rewards without a value function or a graph. It achieves the second-best average rank against six model-free baselines and outperforms the graph-free planner of a recent model-based method in all environments.
