---
title: "Sixteen electrodes approximate full-vest electrocardiographic imaging in real-world clinical recordings"
category: "Health & Medicine"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25537"
authors: ["Fuping Wu, Hong Shen Wong, Keenan Saleh, Akriti Naraen, Jack Samways, Nadine Ali, Ji-Jian Chow, Johanna Tonko, Rahul Ghelani, Xiahai Zhuang, Choon Hwai Yap, Prapa Kanagaratnam, Matthew Shun-Shin, Zachary Whinnett, Ahran Arnold"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 45
guid: "oai:arXiv.org:2612.25537v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Electrocardiographic imaging (ECGi) maps cardiac activation noninvasively. Accurate maps have required a single-use vest of around 250 electrodes, whose cost, application time and channel loss limit ECGi to specialised centres. Here, we show that 16 electrodes can approximate the vest for activation mapping. A position-queried masked autoencoder (PosQ-MAE) completes the body-surface potentials from a few electrodes at known torso positions before a standard inverse solution. We use 1,392 clinical vest recordings from 266 patients, including a held-out cohort for testing, and emulate the 16-electrode condition by masking the other vest channels. The error of the 16-electrode activation maps against the commercial reference is within 2ms of that of the full-vest maps. For clinical measures of conduction delay and dyssynchrony, the mean difference from the full vest is within pre-specified equivalence margins (intraclass correlation 0.72-0.98). The completion is more accurate in activation time than interpolation and three other learned methods. It remains accurate at electrode positions not used in training and is no more sensitive to channel loss than the full vest.
