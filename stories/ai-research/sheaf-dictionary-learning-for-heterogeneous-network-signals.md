---
title: "Sheaf Dictionary Learning for Heterogeneous Network Signals"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.02783"
authors: ["Leonardo Di Nino, Lorenzo Marinucci, Gabriele D'Acunto, Sergio Barbarossa, Paolo Di Lorenzo"]
date: "Thu, 03 Dec 2026 00:00:00 -0500"
score: 10
guid: "oai:arXiv.org:2612.02783v1"
image: ""
generated: "2026-12-03T19:04:10+05:30"
---

Graph dictionary learning builds representation atoms from graph filters, so coding reflects the sparse superposition of localized processes and in this sense it shapes the representation task through the geometric properties of the network itself. However, graph-based models are limited to modeling scalar signals interacting through scalar edge weights. In this paper, we extend dictionary learning to network sheaves, which equip a network with vector spaces on nodes and edges and with linear maps describing how information propagates between them. We preserve the topology-aware structure of graph-based methods by embedding the sheaf into the dictionary itself, built as a concatenation of sheaf convolutional filters. This enables the sparse representation of a broader class of signals, heterogeneous both in their local structure on the nodes and in the processes coupling them. Additionally, our framework handles partial information settings, in which either the sheaf or the network connectivity is not known a priori. When tested on synthetic data with varying sample sizes and sparsity levels, our method performs comparably to an oracle method equipped with the ground-truth dictionary.
