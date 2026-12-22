---
title: "Optimizers through the Lens of Fixed-Point Iterations"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.29715"
authors: ["Tao Jiang, Tong Yang, Yuejie Chi, Ashok Cutkosky, Dominik Kallusky, Aaron Defazio, Lin Xiao"]
date: "Mon, 21 Dec 2026 00:00:00 -0500"
score: ""
guid: "oai:arXiv.org:2612.29715v1"
image: ""
generated: "2026-12-22T15:39:23+05:30"
---

The variety of momentum used in deep learning optimizers requires a general framework to understand their effectiveness and develop more powerful schemes. We present a framework of fixed-point iterations---specifically, the inertial Krasnosel'ski\u{\i}--Mann (iKM) iteration---and show that it subsumes many forms of momentum as special cases, including their combinations with different inner optimizers in both single- and double-loop algorithms. In addition, we derive a momentum-of-momentum (M2) optimizer based on the general iKM iteration. We conduct extensive experiments on training large language models and show that the M2 optimizer consistently outperforms specialized momentum methods. We also investigate iteration-dependent hyperparameter scheduling for the M2 optimizer by adapting a near-optimal iKM parameter schedule. The adapted schedule further improves upon the best-tuned constant parameters.
