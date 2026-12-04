---
title: "Scaling fMRI Foundation Models with Native-Space Data from Heterogeneous Public Studies"
category: "Neuroscience & Mind"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.04367"
authors: ["Xujin Chris Liu, Connor Lane, Hassan Muhammad, Tanishq Abraham, Paul Scotti"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 35
guid: "oai:arXiv.org:2612.04367v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

Preparing fMRI for foundation model training usually involves computationally expensive data cleaning and alignment steps, including nonlinear deformation of brains to a shared anatomical template. We test a minimalist approach that preserves brains' native shape and greatly simplifies the preprocessing pipeline, placing more burden on the foundation model. Our pipeline prepares the median participant's data in less than 16 minutes on one CPU core, enabling us to train the first fMRI foundation model on most of OpenNeuro's eligible data: 22,373 recording hours from 837 studies and approximately 30,000 participants. We evaluate the resulting model on seven classification tasks from the Brainmarks benchmark suite. We hypothesized that native-space pretraining would trail template-space pretraining at matched data scale and that scaling to more data would close the gap. Surprisingly, the two perform roughly on par, and at a fixed training budget, more data gives modest gains. Our work is an initial step toward large-scale native-space pretraining. We release our code, training-ready data shards, and pretrained weights. Code and data: https://github.com/SophontAI/native-fmri-pretraining. Weights: https://huggingface.co/medarc/native-fmri-pretraining.
