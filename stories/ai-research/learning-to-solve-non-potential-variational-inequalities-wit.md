---
title: "Learning to Solve Non-Potential Variational Inequalities with Amortized Extragradient"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.02714"
authors: ["Benjamin Hudson, Rui Yao, Kenan Zhang, Laurent Charlin, Emma Frejinger"]
date: "Thu, 03 Dec 2026 00:00:00 -0500"
score: 10
guid: "oai:arXiv.org:2612.02714v1"
image: ""
generated: "2026-12-03T19:04:10+05:30"
---

Non-potential variational inequalities (VIs) model equilibria in multi-agent systems where agents pursue heterogeneous objectives, such as energy markets, online auctions, and transportation networks. Designing such systems requires computing equilibria under different parameters, which quickly becomes prohibitively expensive with existing VI solvers. Amortized optimization offers a solution, yet existing approaches struggle on these problems: a rotational component in the VI operator Jacobian means there is no underlying scalar objective (i.e., potential) to descend. We propose AmortizedEG, which uses gradient descent to train a model mapping problem parameters directly to equilibria. Model predictions provably converge to solutions of any fixed set of monotone Lipschitz VIs. In random zero-sum games, a model trained using our method achieves a lower natural residual than the same model trained by gradient descent on the Nikaido-Isoda gap (NashConv) and, using a softmax projection, also a lower gap. In spatial price equilibria, the accuracy of self-supervised amortized optimization degrades as the rotational component of the operator Jacobian strengthens, while our method remains accurate, and using its predictions to warm-start a classical solver is faster than solving from cold.
