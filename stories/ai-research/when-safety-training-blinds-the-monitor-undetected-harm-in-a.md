---
title: "When Safety Training Blinds the Monitor: Undetected Harm in a Solvable Model"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.35770"
authors: ["Sebastian Lee, Andrew Saxe"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 62
guid: "oai:arXiv.org:2612.35770v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

It is well known that training against a monitor can lead to behaviours such as obfuscation, whereby models learn to evade the monitor without necessarily reducing harm (avoid getting caught rather than avoid cheating). This is an example of a broader phenomenon known as Goodhart's law. Even if avoided directly, monitor training conventionally relies on data from a helpful-only model---a model trained without safety refusals or harm constraints, and the same model that provides data for safety training. In this work we present a minimal solvable model of the interaction between a monitor and safety training, highlighting the equivalence between this correlated data provenance and direct instances of Goodhart's law. We demonstrate the impact of this effect on hyper-parameter choices as well as red-teaming and data collection, and show it can appear beyond the toy model in language model post-training.
