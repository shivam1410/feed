---
title: "Predicting Multicomponent Mixture Properties with Hierarchical Representation Learning"
category: "Chemistry & Materials"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.02688"
authors: ["Luca Mondonico, Jacob Florian, Ryan Lam, Yi Cui, Zhenan Bao"]
date: "Thu, 03 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.02688v1"
image: ""
generated: "2026-12-03T19:04:10+05:30"
---

The properties of multicomponent mixtures, from battery electrolytes to ionic liquids and deep eutectic solvents, depend on the molecular structure of each component, the composition and the interactions among components. Machine-learning models for such mixtures often assign fixed solvent and salt roles or accept only a single salt, which limits the formulations they can represent. Here we introduce PerForm, a hierarchical model that represents a mixture from chemical moieties to molecules to the full formulation and treats all components interchangeably, so that one architecture handles variable numbers of solvents and salts, including salt-free mixtures, with predictions invariant to component order. On public benchmarks of ionic conductivity, viscosity, density and enthalpy of mixing, PerForm achieves state-of-the-art performance on four of the five tasks against seven baselines, reducing root-mean-square error by up to 26% relative to the strongest baseline, without pretraining or three-dimensional structures. Ablations attribute this performance to both the moiety-level molecular encoder and attention across components, and the model generalizes to unseen compositions. We further validate PerForm experimentally by measuring the conductivity of published electrolyte formulations excluded from its training data.
