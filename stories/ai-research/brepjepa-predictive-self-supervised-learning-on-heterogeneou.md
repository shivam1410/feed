---
title: "BRepJEPA: Predictive Self-Supervised Learning on Heterogeneous B-Rep Graphs"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.35067"
authors: ["Konstantinos Gkrispanis, Stavros Nousias, Andr\\'e Borrmann"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2611.35067v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

We introduce BRepJEPA, the first joint-embedding predictive pretraining method for B-Reps. Unlike existing reconstruction-based methods for CAD, BRepJEPA predicts the latent representations of masked boundary loops, oriented edges, region boundaries, and faces from the rest of the solid. Our targets average normalized states across all layers of an exponential-moving-average teacher, while a sketched isotropic-Gaussian regularizer prevents dimensional collapse. We pretrain on 100k ABC solids and evaluate on four tasks against BRepMAE, Brep2Shape, UV-Net, and Graph-JEPA using their official implementations. BRepJEPA is the strongest of the evaluated frozen encoders on every task, with the largest margins when labels are scarce. Ablations show that multi-depth targets contribute most of the gain and that topology-defined targets provide additional improvements. These results establish latent prediction as an effective means of pretraining B-Rep encoders.
