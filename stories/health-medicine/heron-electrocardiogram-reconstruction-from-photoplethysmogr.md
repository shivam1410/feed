---
title: "HERON: Electrocardiogram Reconstruction from Photoplethysmography with Multimodal Conditioning"
category: "Health & Medicine"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00225"
authors: ["Shuitsu Koyama, Shuntaro Suzuki, Shunya Nagashima"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.00225v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

Photoplethysmography (PPG) is a leading non-invasive technique for continuous cardiovascular monitoring, and generative models have recently enabled the reconstruction of electrocardiogram (ECG) waveforms from it. However, existing methods condition only on PPG, discarding the accelerometer and temperature channels that wearable devices record alongside it, although motion artifacts and temperature variation are important sources of PPG degradation. We propose a modality-masked conditioning mechanism for flow-matching ECG reconstruction, which injects temporally aligned channels (PPG and acceleration) into the sequence stream and slowly varying channels (temperature) into the timestep embedding, with an availability mask so that a single model serves PPG together with any subset of the auxiliary channels. We evaluate it on four real-world PPG datasets under a subject-disjoint protocol against six retrained prior methods. The proposed method achieved a lower heart rate error than all six baselines on every dataset.
