---
title: "Early Memories Don't Fade Easily: On the Difficulty of Unlearning Pretraining Knowledge"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.29954"
authors: ["Ali Ebrahimpour Boroojeny, Yian Wang, Varun Chandrasekaran"]
date: "Mon, 21 Dec 2026 00:00:00 -0500"
score: ""
guid: "oai:arXiv.org:2612.29954v1"
image: ""
generated: "2026-12-22T15:39:23+05:30"
---

Machine unlearning aims to remove the influence of specific training data from a deployed model. Existing benchmarks introduce the forget set through a brief fine-tuning stage after pretraining, so they primarily evaluate the removal of recently acquired knowledge. In practice, however, deletion requests may concern data encountered during pretraining itself. Whether these two settings are equally difficult remains poorly understood. We study how the stage at which knowledge is acquired affects its subsequent removal. We hypothesize that data introduced earlier and maintained during training can become more strongly integrated with representations that are subsequently reused, whereas data introduced later may induce more localized changes. We theoretically analyze this training-history effect, first characterizing how forget-set influence accumulates along the optimization trajectory and then showing, in a two-layer linear model, that earlier introduction of the forget data leads to greater parameter displacement from the retain-only solution through shared feature directions. We further establish a monotonic ordering in function-space discrepancy and a stage-dependent lower bound on geometric unlearning cost. To test this hypothesis, we train language models from scratch while controlling when the forget set is introduced. Across different models, unlearning methods, and evaluation metrics, we find that knowledge maintained from earlier stages of pretraining is consistently more difficult to remove than the same knowledge introduced later. These results show that two models can fit the same forget data similarly yet differ substantially in how that knowledge is represented in their parameters and how readily it can subsequently be removed, depending on when the data entered training.
