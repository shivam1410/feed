---
title: "RF-SENSE: Passive RF Sensing for Dismount Localization in Occluded Environments"
category: "Robotics & Engineering"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38082"
authors: ["Shafi Ullah Khan, Madan Baduwal, Vini Chaudhary, Debashri Roy"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.38082v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Sensing supports situational awareness by revealing the location and movement of personnel in mission-critical defense and security operations. Electro-optical and infrared sensors provide detailed observations, but vegetation, structures, and canopies can interrupt visual tracking. Transmissions carried by dismounts offer a complementary radio-frequency (RF) sensing opportunity. Conventional time-difference-of-arrival (TDoA) localization uses delays measured across passive receivers, yet multipath, timing errors, and ambiguous correlation peaks can degrade its position estimates. We propose a causal multitask Transformer that combines observations from three passive RF receivers and captures temporal dependencies in their spectral features. A shared encoder supports two tasks: inferring dismount motion state and directly estimating ground-plane position. Evaluation on the ESCAPE II multiple-dismount data yields 94.14% balanced accuracy for motion inference and median localization errors of 0.74, 0.38, 4.88, and 3.58 m for dismounts 1, 2, 3, and 5, respectively. We compare localization against a quality-gated TDoA baseline and project RF estimates into camera frames for diagnostic visualization.
