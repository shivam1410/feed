---
title: "Data-Augmented State-Space Modelling for Fertiliser-Aware Decision Support in Precision Agricultural Automation"
category: "Climate & Energy"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.35357"
authors: ["Gaoshan Bi, Tong Liu, Yu Zhang, Qing Xue, Yang Li, Po Yang"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 40
guid: "oai:arXiv.org:2611.35357v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

Accurate prediction of fertiliser-induced nitrous oxide (N2O) emissions is crucial for optimising sustainable fertiliser strategies that reduce greenhouse gas (GHG) emissions while maintaining crop yields. However, most existing studies struggle to effectively capture long-range temporal dependencies with limited agricultural data, and lack integration with agricultural management systems that combine N2O prediction with data management and precision fertilisation. In this work, we present DA-Mamba, a data augmentation-enhanced state space framework for single- and multi-step prediction of fertiliser-induced N2O emissions. The framework captures long-range temporal dynamics and high-order interactions among multivariate agro-environmental variables. On public fertiliser-induced N2O datasets, DA-Mamba achieves state-of-the-art results, improving single-step prediction accuracy by up to 12.0% (RMSE) and 25.8% (MAE) over six baselines, and multi-step forecasting by 2.0% (RMSE) and 4.8% (MAE) over three baselines. We further deploy DA-Mamba as a containerised microservice within ParallelFarm, a precision fertilisation and farm management system, which ingests weather, soil, and management data in real-time to generate optimised fertiliser plans and field-level N2O forecasts. Predictions are continuously refined through ongoing on-farm trials and automated retraining in a closed-loop workflow, with chamber-based measurements from field sites in the United Kingdom supporting external validation and dataset expansion.
