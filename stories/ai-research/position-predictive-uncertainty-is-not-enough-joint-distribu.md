---
title: "Position: Predictive Uncertainty Is Not Enough -- Joint Distribution for Full Uncertainty Representation"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.37968"
authors: ["Adri\\`a Aldom\\`a, Unai Gurbindo, Axel Brando"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2611.37968v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

When AI is deployed in safety-critical domains, erroneous and overconfident predictions can have severe consequences, making comprehensive uncertainty quantification (UQ) essential for responsible decision-making. Current UQ methods based on epistemic and aleatoric decomposition are insufficient for fully understanding the problem, a limitation further compounded by treating these terms in isolation from uncertainty about the domain. Our position claims that any meaningful analysis must account for three sources of uncertainty -- domain, epistemic, and aleatoric -- and that only the joint distribution p(x,y|\mathcal{D}) provides a coherent representation of them. We mirror prior findings showing that information-theoretic UQ methods are suboptimal in ID and OOD settings, mainly due to the difficulty of disentangling epistemic and aleatoric components. We argue that modeling the unconditional distribution p(x|\mathcal{D}) is necessary to account for input validity, giving rise to a third class of uncertainty: domain uncertainty. Finally, by jointly considering the domain distribution and the conditional distribution p(y|x,\mathcal{D}), we argue that their product, p(x,y|\mathcal{D}), captures all relevant sources of uncertainty.
