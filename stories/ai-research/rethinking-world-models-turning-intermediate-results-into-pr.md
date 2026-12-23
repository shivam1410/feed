---
title: "Rethinking World Models: Turning Intermediate Results into Premises"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.35533"
authors: ["Mohan Liu"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 50
guid: "oai:arXiv.org:2612.35533v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

We ask how a neural network should organize its computation, and use this question to examine the design of world models. We propose an ideal state machine that can discover and evaluate intermediate propositions or representations on its own. We then train a neural network to approximate this machine directly. With about one tenth as many parameters as LeWM (1.8M versus 18M) and just one epoch of training, our model improves mean success on the generalization sets of four visual control tasks by 16.25 percentage points. Fitting the state machine to LeWM's representations also substantially improves planning on Push-T. Experiments that intervene on the intermediate propositions show that the machine makes use of what it generates.
