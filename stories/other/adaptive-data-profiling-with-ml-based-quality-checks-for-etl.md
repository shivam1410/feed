---
title: "Adaptive Data Profiling with ML-Based Quality Checks for ETL Pipeline Quality and Cost Optimization"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00456"
authors: ["Koorosh Komeili Zadeh, Joost Visser, Jan N. van Rijn"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 10
guid: "oai:arXiv.org:2612.00456v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

Extract, Transform, Load (ETL) pipelines guard data quality mostly with rule-based checks. These catch type, null, and range violations, but not values that are technically valid yet far from the historical norm. We study whether a lightweight, per-column machine-learning layer can flag such deviations at the point where data first enters the pipeline, following the shift-left principle. We build a complete ETL pipeline and add an adaptive profiler: for each configured column an Optuna search selects a classical PyOD detector and its hyperparameters, and the fitted model scores incoming batches. We evaluate on two seasonal domains, hourly weather across five cities and British electricity demand, using injected anomalies as ground truth, and we report three findings. First, detection quality depends strongly on the column: columns with tight, predictable distributions (surface pressure, soil moisture) are detected reliably (F2 above 0.9), while skewed or noisy columns (precipitation, temperature in variable climates) are not. Second, an empirical cost model predicts per-column training time from data size, column count, and search budget, and matches measured times within a few percent, so overhead is predictable before deployment. Third, under identical selection and optimisation procedures, the classical methods outperform deep anomaly detection methods on both accuracy and cost on these low-dimensional columns. The approach is well suited to columns with stable, predictable distributions and less effective on noisy or irregular ones. We release the code, data and experiment scripts, so that the system can be deployed and the analysis reproduced and extended.
