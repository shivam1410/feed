---
title: "ForgeLM: a solver-grounded language model for steel frame design"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.29850"
authors: ["Mingyu Li, Ruda Zhang"]
date: "Mon, 21 Dec 2026 00:00:00 -0500"
score: ""
guid: "oai:arXiv.org:2612.29850v1"
image: ""
generated: "2026-12-22T15:39:23+05:30"
---

Language-model design agents can return a structural design that fails the code check with no sign that it does. Borrowing the world-model idea from model-based reinforcement learning, we fine-tune an 8B language model on finite-element results to predict, before any analysis, whether a planar steel frame under one load combination passes the code check, which provisions it fails and which member governs. We test this checker in two roles on a benchmark of 479 problems over four design tasks, which will be released with the finite-element engine. As a reviewer of a general-purpose language model's designs, it raises the share delivered compliant on every task, by 12 to 28 percentage points. As the acceptance test of a search that removes steel without any solver result, it returns frames lighter than direct generation and nearer an optimiser reference weight, at some loss of compliance. The checker's predictions stay calibrated inside a measured range of the training distribution; beyond it, the checker still ranks designs but its predicted utilisations lose calibration. A learned code check can thus screen designs while they are formed, with the solver confirming the final design once.
