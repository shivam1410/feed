---
title: "Motion Boundary Detection with Pooled Global Context: Early Exit and Continual Learning on CompMo"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.37880"
authors: ["Andreas Hirnsperger, Bertram Taetz"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.37880v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

We study TA-HRM, a fast-slow architecture with pooled global attention for detecting semantic boundaries in 3D motion. On CompMo, a fixed one-cycle exit was fastest on the same multidepth-supervised backbone and nearly matched the best deployable test F1@5 in both full-sequence and final-stage continual evaluation. Neither the learned halt-continue head nor a confidence rule showed a clear F1 gain over one cycle in paired test-sequence resampling. With frozen weights and the same decoder, overlapping attention windows improved the local Transformer from 0.8096 to 0.8162 IID F1@5 and raised recall near the original window edges, at about 31% higher forward latency. In shared-output domain-incremental evaluation, the window midpoint alone achieved 0.400 macro-F1@5, highlighting a positional prior in the annotation-defined task.
