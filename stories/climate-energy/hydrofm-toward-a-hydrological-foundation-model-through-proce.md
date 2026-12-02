---
title: "HydroFM: Toward a Hydrological Foundation Model through Process-Informed Adaptation"
category: "Climate & Energy"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00328"
authors: ["Yutong Bi, Xiaofeng Liu, Yuan Yang, Carson Dudley, Reiden Magdaleno, William S. Currie, Samet Oymak"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 35
guid: "oai:arXiv.org:2612.00328v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

Reliable streamflow prediction across diverse watersheds requires models that can generalize beyond the hydrological conditions represented in observational training data. Although time-series foundation models offer broadly pretrained temporal representations, their effective adaptation to hydrological prediction and generalization beyond observed basins remain open challenges. We present HydroFM, a step toward a hydrological foundation model that combines general-purpose temporal pretraining, hydrology-specific architectural adaptation, and process-informed training. Training combines uncalibrated SWAT+ simulations from 56,011 watersheds across the CONUS alongside streamflow observations from 590 CAMELS basins, gradually shifting toward observed data. We evaluate 14-day probabilistic streamflow forecasts on temporally held-out observations and 1,788 unseen basins. HydroFM performs comparably to a task-specific encoder-decoder LSTM on the temporal holdout but achieves much higher skill at the unseen gauges. At day 14, median Nash-Sutcliffe efficiency is 0.713, compared with 0.599 for fine-tuned Chronos-2 and 0.364 for the LSTM. HydroFM also improves probabilistic scores relative to fine-tuned Chronos-2, although prediction intervals under-cover. Within a fixed training-window budget, simulations improve performance beyond the observational training basins while leaving temporal-holdout performance largely unchanged. Gains are largest in small basins and those most similar to the training set at day 1, but shift toward large, strongly regulated, and more novel basins at longer leads. These findings support process-informed adaptation as an important step toward hydrological foundation models.
