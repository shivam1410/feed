---
title: "Cross-Modal Prediction of fNIRS Haemodynamics From Infra-Slow EEG: Ridge Regression, Shared Low-Rank Space and Two-Run Calibration"
category: "Neuroscience & Mind"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38196"
authors: ["Rafsan Jany, Muntasir Hossain, Maisha Rahman"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 28
guid: "oai:arXiv.org:2611.38196v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Objective: Estimating haemodynamic signals from scalp electroencephalography (EEG) would allow low-cost monitoring, but cross-person prediction is close to chance after conventional filtering. We tested whether the band removed by that filtering carries the missing information. Methods: We analysed simultaneous EEG and functional near-infrared spectroscopy (fNIRS) from 88 people in four cohorts from three laboratories, and EEG with functional magnetic resonance imaging (fMRI) from 27 people. Ridge regression on EEG below 0.5 Hz was compared with band-power models under leave-one-person-out, leave-one-run-out and frozen-transfer validation. Pass rules were set before each test, amended tests are labelled, and Bonferroni correction covered all attempts. Results: In hBCI, a 0.5-45 Hz band-pass cut cross-person oxyhaemoglobin prediction by a deep network from Pearson r = 0.158 to 0.019. Infra-slow EEG gave r = 0.135-0.203 in three cohorts, against 0.006-0.045 for band power; one had poor optical coupling, the advantage was not established in a fourth cohort, and it depended on the analysis form in two. One shared EEG space predicted fNIRS and fMRI in unseen people (fMRI p = 0.0001) without loss for either. After two calibration runs, EEG-only models exceeded each person's mean response by 0.059-0.176, and the calibration score predicted later accuracy (Spearman rho = 0.56-0.90). Band power led local oxyhaemoglobin by 6 s in hBCI (29 of 29 people, Wilcoxon p < 0.0001). Models frozen in one laboratory did not transfer to another. Conclusions: Infra-slow EEG carries person-specific information about haemodynamics. Calibration with paired recordings is a promising route to EEG-only monitoring.
