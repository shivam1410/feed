---
title: "Understanding Transformer Training Dynamics via Decompilation"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38070"
authors: ["Michael Y. Hu"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 45
guid: "oai:arXiv.org:2612.38070v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Training data interventions, such as adding new datasets or changing data mixtures, are typically judged by loss curves, which show how quickly a model improves but not what changes inside the model. Comparing circuits across training runs, architectures, and model sizes is difficult because different parts of the models can perform the same computation. In this work, we decompile transformers into executable programs to track and compare learned mechanisms across training. We prune models into sparse RASP-like circuits and match their attention heads to a library of simple Python functions that specify the positions where each head attends. Across formal-language pre-pretraining, synthetic and natural-language data mixing, and five model sizes (70M-1.4B parameters), we find that the circuits we study are conserved up to attention head permutations and small program rewrites. Data interventions primarily change when and how strongly these circuits form, with earlier formation tracking the points where loss and accuracy diverge between runs. Decompiling weights into programs lets us compare training recipes by specific mechanisms arising in language models, not just the losses they reach.
