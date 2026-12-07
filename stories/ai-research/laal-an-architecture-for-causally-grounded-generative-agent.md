---
title: "Laal: An Architecture for Causally-Grounded Generative Agent Simulation"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.06607"
authors: ["Chad R. Evans, Donald Martin Jr"]
date: "Mon, 07 Dec 2026 00:00:00 -0500"
score: 50
guid: "oai:arXiv.org:2612.06607v1"
image: ""
generated: "2026-12-07T19:23:50+05:30"
---

We introduce Laal, an architecture that couples validated system dynamics (SD) models with large language model (LLM) generative agents through a bidirectional interface. Laal is the implementation of an LLM-SD hybrid architecture in which SD model state constrains what agents perceive and which actions are feasible, while aggregated agent behavior drives SD flows, with information exchanged in both directions at every simulation time step. The architecture addresses the critical 'system-blindness' gap in agent evaluation: assessing generative models on static datasets rather than in dynamic environments where decisions produce cascading downstream consequences. Laal resolves this by grounding and evaluating agents within validated system dynamics models that supply the formal temporal, structural, and causal constraints such environments require. We describe the architecture, a runtime equation engine (the SD Bridge), a five-module agent system, and condensed context summaries for long-horizon simulation. We validate the architecture on the Beer Distribution Game, the canonical structural-validation case in system dynamics. Across twenty 52-week runs Laal reproduces the bullwhip effect, in which agent behavior generates increasingly large order swings upstream. Supplying agents with an explicit statement of the game's canonical role theory amplified that behavior further while leaving almost no trace in the agents' written reasoning. The runs surface a failure mode we term coordinated rational shutdown (a sustained period in which at least three supply-chain stages simultaneously place zero orders for most of the remaining simulation horizon), and show that LLM agents that explicitly verbalize the bullwhip hazard produce it anyway. We highlight empirical evidence that domain vocabulary in traces does not entail structural awareness in behavior.
