---
title: "Operator Learning with Spatial-Temporal Disentanglement for Multi-Scale Long-Term Dynamics Prediction"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38404"
authors: ["Chunhe Liu, Yining Qin, Yipeng Huang, Xin Zhang, Zhenzhong Wang, Min Jiang"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 22
guid: "oai:arXiv.org:2611.38404v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Learning operators for time-evolving physical fields is central to modeling complex dynamical systems. Existing neural operators typically encode spatial and temporal information into a shared latent space, where the two components are entangled, hindering the explicit modeling of multiscale physical details and temporal dynamics. To address this, we explicitly disentangle the time-evolving fields into separate temporal and spatial components at multiple scales, rather than compressing them into a unified latent space. Specifically, we apply a 2-D wavelet decomposition along the spatial dimensions to capture global physical structures as well as fine-grained spatial details, and a 1-D Haar wavelet decomposition along the temporal dimension to model temporal evolution trends. Building upon this decomposition, we further devise a Fourier branch block to capture long-range dependencies across both space and time. On representative multi-physics benchmarks, our approach not only outperforms state-of-the-art neural operators in accuracy and robustness, but also maintains reliable performance under limited data, noisy inputs, and super-resolution evaluation.
