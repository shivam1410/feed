---
title: "Append-Observational Geometry and Nonlinear Widths of Softmax Attention States"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38381"
authors: ["Jun He, Deying Yu"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 35
guid: "oai:arXiv.org:2611.38381v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Softmax attention exposes normalized outputs while concealing historical normalization mass, so distinct histories agreeing on every current query can diverge after receiving the same new key-value tokens. We model attention states as additive numerator-partition pairs equipped with an append-observational metric measuring worst-case distinguishability under common continuations, together with a positive-cone embedding establishing maximum-error merge stability and quantitative conditions for append-robust approximation. Using continuous nonlinear widths, we construct variable-key histories with identical normalized outputs that nonetheless require full local representation dimension under future appends, and show this obstruction persists under repeated permitted unit-weight appends. For a structured multi-session harmonic family, we derive matching collective representation bounds separating shared from independently observable information. Finally, we establish indefinite-horizon maintenance via positive moment-preserving recompression and show how existing attention coresets inherit append-robust certificates after appropriate reweighting. All results hold for bounded single-head softmax attention under exact arithmetic and open-loop continuations.
