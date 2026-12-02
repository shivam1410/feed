---
title: "Superposition and Adversarial Robustness Under Controlled Scale"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00222"
authors: ["Indranil Das, Ashlesha Chaudhari, Umamaheswar Edara, Monica Spisar"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.00222v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

Two published measures disagree on how adversarial training affects superposition, one finding that it falls and the other that it rises; each is used to judge the degree to which robust models are interpretable. Since adversarial training changes the size of weights and activations, and each measure responds to size, we investigate the role of scale, with a global rescale of activations to a common norm and a preregistered decision rule. In a toy model, a norm-matched weight penalty is at least as robust as adversarial training, so the fall of both weight measures is a scale artifact; on twenty CIFAR-10 ResNet-18s, the effective feature count still rises under the rescale, with its slope reduced by only 9.5%, and the normalized TopK error also rises, opposite to its published fall. Scale thus explains the fall of the toy's weight measures but not the rise in the effective count, which reads breadth of activity rather than stored features; as the TopK error falls on released ImageNet ResNet-18s (preliminary), the disagreement appears to depend on the model set more than the measure, and activation measures should be reported with and without the rescale.
