---
title: "Transferability of Spatiotemporal coVariance Neural Networks for Multiscale fMRI Analysis"
category: "Neuroscience & Mind"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.04584"
authors: ["Saurabh Sihag, Andrea Cavallo, Yucheng Zhu, Elvin Isufi, Gonzalo Mateos, Alejandro Ribeiro"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.04584v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

Brain activity measured with functional magnetic resonance imaging (fMRI) can be represented at multiple spatial resolutions via different brain atlases. However, machine learning models are typically designed for a single resolution and cannot process data at other resolutions. We investigate the transference of spatiotemporal coVariance neural networks (STVNNs) across multiscale blood oxygenation level--dependent (BOLD) activity. STVNNs process multivariate time series using polynomials of the spatial covariance matrix combined with temporal convolutions. Because their number of learnable parameters does not depend on the number of regions, an STVNN trained at one resolution can be applied at any other resolution without retraining. Leveraging graphon theory, we show that if the multiscale data and their covariance matrices are discretizations of a common continuous limit, the outputs of an STVNN applied at resolutions $m_1$ and $m_2$ are close, with a bound that decays as $\mathcal{O}\big(m_1^{-(3\zeta/2-1)} + m_2^{-(3\zeta/2-1)}\big)$ for $\zeta\in(2/3,1]$. On resting-state fMRI from the Human Connectome Project, an STVNN trained to forecast BOLD activity at one resolution retained its performance when transferred to other resolutions, and region-level associations between forecasting error and age persisted across scales. These results motivate forecasting errors obtained from STVNNs as candidate biomarkers robust to the choice of brain atlas.
