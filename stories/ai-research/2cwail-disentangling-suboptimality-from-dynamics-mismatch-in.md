---
title: "2CWAIL: Disentangling Suboptimality from Dynamics Mismatch in Cross-Domain Imitation Learning"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38318"
authors: ["Ngoc Minh Luu, Mohammad Abdi, Minh Duong Nguyen, Nathaniel D. Bastian"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.38318v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Imitation Learning (IL) usually assumes demonstrations that are optimal, action-labelled, and generated in the same domain as the learner. We study the setting in which all three assumptions fail at once: suboptimal, action-free demonstrations collected in a source domain whose transition dynamics differ from the learner's. Existing confidence-based methods use source-quality information to reweight imperfect demonstrations. Such information alone does not establish whether a source transition is compatible with target dynamics, motivating an additional target-compatibility signal. We propose Cross-domain Confidence Weighted Adversarial Imitation Learning (2CWAIL), a unified framework with three components: (i) a cycle-consistent latent alignment module that maps source expert observations into the target latent space without paired data; (ii) an Inverse Dynamics Model (IDM) that recovers proxy actions in the target domain, enabling imitation without expert actions; and (iii) a cross-domain confidence weighting scheme that adjusts supplied or predicted source-confidence scores using the Kullback-Leibler (KL) divergence between learned transferred and target transition models, and reweights the Generative Adversarial Imitation Learning (GAIL) objective accordingly. Extensive experiments on continuous-control benchmarks with imperfect demonstrations demonstrate that 2CWAIL consistently outperforms existing confidence-based IL methods, both within the source domain and under cross-domain transfer.
