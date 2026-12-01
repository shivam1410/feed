---
title: "WEAVE: Weather-field Exchange for Atmospheric Variable Estimation"
category: "Climate & Energy"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38110"
authors: ["Anurup Naskar, Pritthijit Nath"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 40
guid: "oai:arXiv.org:2611.38110v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Temperature, water-vapour mixing ratio, and vertical velocity all describe the same evolving atmosphere, yet are commonly denoised independently. In this study, we introduce WEAVE (Weather-field Exchange for Atmospheric Variable Estimation), a residual DnCNN that combines field-specific pathways with shared multivariate context to reconstruct all three fields simultaneously. On processed ARM Southern Great Plains observations under matched 40% Gaussian corruption, WEAVE outperforms a training-calibrated anisotropic Gaussian smoother across every displayed field and metric. Compared with three independent DnCNN baselines, the simultaneous model improves mixing-ratio RMSE, PSNR, and SSIM across all five matched initialisations, while temperature improves in three of five initialisations for RMSE and PSNR and in all five for SSIM. WEAVE also uses 11.23% fewer parameters, achieves stronger spectral fidelity across all three fields, and retains information relevant to a vertical-motion regime diagnostic. Together, these results show that shared atmospheric structure can improve denoising with lower model complexity, providing a promising foundation for future multivariate reconstructions of atmospheric observations.
