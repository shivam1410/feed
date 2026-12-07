---
title: "Judging chains of thought before they end"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.06454"
authors: ["Akshay Balsubramani"]
date: "Mon, 07 Dec 2026 00:00:00 -0500"
score: 40
guid: "oai:arXiv.org:2612.06454v1"
image: ""
generated: "2026-12-07T19:23:50+05:30"
---

A reasoning model works through a chain of thought before it answers, and every step it writes costs computation. Serving or training one means deciding when a chain's answer is settled enough to stop, how to split a budget across problems, and how to reward steps. A process reward model, a second model that grades each step, turns a chain into a running tally of evidence on whether its final answer will be right. When the grades are calibrated and, given whether the chain is correct, independent and equally informative, a correct chain needs on average about $\log((1-\delta)/\delta)/K$ steps to call its outcome with confidence $1-\delta$, where $K$ is the evidence one grade adds. So more confidence costs only logarithmically more steps, while a scorer half as sharp doubles them. The paper proves this law, extends it to grades whose sharpness drifts along the chain, and uses it to build a stopping rule, a recalibration fitted on held-out labels, a meter that ranks problems by difficulty from their first steps, and a rule for splitting one budget. It also builds a per-step training reward whose total over a chain is the outcome reward plus a bonus on the scorer's final confidence. A chain's length is the time its evidence takes to become decisive, so a scorer twice as sharp roughly halves the reasoning needed for a confident verdict.
