---
title: "Spatiotemporal Learning of Microstructure Evolution in Coupled Phase-Field Systems from Partial Physical State Observations"
category: "Chemistry & Materials"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00201"
authors: ["Naga Sri Madhavareddy, Michael Trimboli, Ke-Gang Wang, Xianqi Li"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.00201v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

Accurate prediction of microstructure evolution is important for understanding and accelerating materials processes, yet forecasting coupled phase-field dynamics from incomplete physical-state observations remains challenging. In this work, we investigate a fully convolutional, non-recurrent spatiotemporal learning framework for predicting microstructure evolution in two distinct coupled phase-field systems: diffusion-driven phase coarsening and dendritic growth. Using only single-channel microstructure sequences rather than the complete set of coupled physical fields, the framework learns to predict future morphological evolution through direct multi-frame forecasting and iterative long-horizon prediction. For phase coarsening, the model reproduces particle growth and disappearance, with predicted particle-size distributions and coarsening statistics showing good agreement with reference simulations. Long-horizon experiments demonstrate that meaningful statistical evolution trends can be captured even as spatial prediction errors accumulate. Comparisons of different forecasting configurations further reveal differences between pixel-wise accuracy and the computational efficiency of direct multi-frame prediction. For dendritic growth, the framework captures anisotropic crystal growth and secondary branching structures, as demonstrated by geometric descriptors and skeleton-based morphological analysis. The fully convolutional architecture also enables efficient inference without recurrent hidden-state propagation. These findings demonstrate the potential of spatiotemporal learning for predicting complex microstructure evolution from partial physical-state observations, while highlighting the importance of evaluating both spatial accuracy and physically meaningful morphological statistics.
