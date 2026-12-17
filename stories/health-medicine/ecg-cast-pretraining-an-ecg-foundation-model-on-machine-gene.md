---
title: "ECG-CAST: Pretraining an ECG Foundation Model on Machine-Generated Interpretations"
category: "Health & Medicine"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25692"
authors: ["Nima Hadidi, Michael Yuan, Jonathan C. Kao"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 35
guid: "oai:arXiv.org:2612.25692v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Can routine machine interpretations of electrocardiograms (ECGs) supervise an ECG foundation model? ECG-CAST (Computer-Annotated Supervised Training) is a structured state space model (S4) pretrained to predict 86 machine-reported findings on 709,587 MIMIC-IV-ECG recordings. We compared ECG-CAST with an identical 250 Hz S4 trained from scratch with R-Drop. On six echocardiographic outcomes in EchoNext, pretraining improved macro AUROC at all eight training sizes for each of three seeds. Mean gains peaked at 410 labeled ECGs (+0.0452, from 0.7218 to 0.7670) and fell to 0.0052 at 26,218 ECGs. Pretraining improved mean macro AUROC on 10 of 11 benchmark tasks, raising the nine-dataset mean from 0.9275 to 0.9386. Three existing ECG foundation models fine-tuned using a published protocol averaged 0.9291--0.9315. These results demonstrate that supervision from routine machine-generated ECG interpretations can yield a compact, competitive foundation model that transfers to echocardiographic outcomes not used as pretraining targets, particularly when labeled ECGs are scarce.
