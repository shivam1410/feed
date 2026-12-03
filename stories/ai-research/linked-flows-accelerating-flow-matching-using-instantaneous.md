---
title: "Linked flows - accelerating flow matching using instantaneous transformations"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.02460"
authors: ["Jed Homer, Nils Sch\\\"oneberg"]
date: "Thu, 03 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.02460v1"
image: ""
generated: "2026-12-03T19:04:10+05:30"
---

Flow matching boasts many advantages over traditional normalizing flows, but still requires expensive evaluations of differential equations for sample generation. We propose a novel framework called linked flow, which after an initial pre-training setup allows for fast and accurate one-step generation of new samples distributed like the original data, as well as density estimation. This is enabled by directly linking data and latent samples by solving a straightforward optimal transport problem. We present an implementation of the linked flow, showing that it outperforms traditional flow matching approaches both in speed and accuracy by at least an order of magnitude.
