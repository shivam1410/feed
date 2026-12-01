---
title: "Do operators need deep learning to forecast shared-bike demand around metro stations? Evidence from Shanghai"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38091"
authors: ["Shuxia Pang, Di Zhu, Wenxiang Li, Qiuyu Liao, Maolin Wang, Tianyi Li"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 18
guid: "oai:arXiv.org:2611.38091v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Bike-sharing operators rely on short-term demand forecasts to rebalance fleets around metro stations, and cities rely on them to manage parking at station entrances. Deep learning models that combine metro ridership with bike activity are increasingly proposed for this task, but the evidence behind them rarely separates the value of the metro data from the value of the model and seldom includes a well-tuned statistical baseline. Operators and transit agencies therefore have little basis for deciding which forecasting system to build or whether to share metro data. Using 20 days of metro fare-collection records and 18.06 million dockless-bike records for 342 stations in Shanghai, we compare a transparent statistical pipeline, three deep learning models with and without metro inputs, and combinations, under one evaluation protocol with held-out test days. Metro data reduce forecast error by 1-3% at station level but by 10-34% for the network total. The choice among deep learning models changes station-level error by at most 3%. The statistical pipeline is as accurate as the best deep learning model at station level, has the lowest mean error for the network total and alone provides calibrated prediction intervals; its error is also 16-41% below the published scores of a graph-based model for the same raw data. For operators, a transparent statistical pipeline is a sufficient default, with deep learning as a complement at the busiest stations. For transit agencies and cities, metro data are valuable mainly for forecasting demand across the whole fleet. Accuracy claims for forecasting tools should be tested against a tuned statistical baseline.
