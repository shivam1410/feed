---
title: "Contract-enabled Communication for Safe Multi-Agent Reinforcement Learning"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00538"
authors: ["Omar Adalat, Edwin Hamel-De le Court, Francesco Belardinelli"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 40
guid: "oai:arXiv.org:2612.00538v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

We study safe learning in cooperative decentralised partially observable Markov decision processes (Dec-POMDPs) with a shared infinite-horizon safety objective and a strict team communication budget. We introduce \emph{communication-aware contract shielding}, in which a decentralised two-phase shield first masks independently selected broadcasts, so every joint combination satisfies the budget constraint and preserves a safe continuation, then masks physical actions using an episode-selected assume-guarantee contract. Each agent's masks read only a finite summary of its local history, and we characterise when a finite shield preserves optimal safe return. To quantify communication, we compute worst-case token usage for a shield and policies whose choice supports depend on its finite memory, and the least such usage among safe deterministic policies using that memory. Our experiments cover 18 algorithmic variants on 7 communication-sensitive environments with up to 10 agents.
