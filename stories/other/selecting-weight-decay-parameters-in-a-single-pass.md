---
title: "Selecting Weight Decay Parameters in a Single Pass"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.29615"
authors: ["Camille Castera, Yann Traonmilin, Jean-Fran\\c{c}ois Aujol"]
date: "Mon, 21 Dec 2026 00:00:00 -0500"
score: ""
guid: "oai:arXiv.org:2612.29615v1"
image: ""
generated: "2026-12-22T15:39:23+05:30"
---

We propose an algorithm that selects the parameter of Tikhonov regularization, or weight decay, in a single pass of gradient descent, instead of solving the regularized problem for many values. Taking inspiration from Morozov's discrepancy principle, we fix a threshold on the sub-optimality of the loss and look for the largest regularization parameter that satisfies it, alternately updating the model and the regularization parameters. We prove linear convergence to the optimal parameter for least squares, and show empirically that the method extends to general losses and mini-batch approximations. In machine learning, it efficiently matches a costly grid-searched weight decay and accelerates grokking without tuning.
