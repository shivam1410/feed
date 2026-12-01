---
title: "Private Synthetic Data Generation for Continuous Data via Adaptive Binning and K-Means"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38458"
authors: ["Koki Kugimiya, Papangkorn Inkeaw, Vorapong Suppakitpaisarn"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2611.38458v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

PrivMRF is a standard method for synthesizing data under differential privacy. However, PrivMRF assumes that input data are categorical, and therefore continuous attributes must be discretized before the method can be applied. A common approach for applying PrivMRF to continuous data is equal-width binning, in which all bins have the same interval size. This approach can incur large information loss when the data distribution is skewed, because many bins contain only a very small number of records. To address this limitation, we propose two discretization methods. The first method is adaptive binning. Each continuous attribute is first divided into very small bins; the noisy frequency of each small bin is then published, and adjacent small bins are merged until each resulting bin has adequate frequency. The second method is based on K-Means. We employ differentially private K-Means to obtain K cluster centers, and define bins according to the range of values closest to each center. The experimental results showed that distribution-aware discretization substantially improved utility over equal-width binning, especially under strict privacy constraints: at privacy loss 0.2, adaptive CDF binning improved accuracy from 0.6345 to 0.7158 on Avila dataset and from 0.9144 to 0.9594 on MAGIC dataset. On Dry Bean dataset at privacy loss 0.1, differentially private K-Means increased macro-F1 from 0.0651 to 0.8718.
