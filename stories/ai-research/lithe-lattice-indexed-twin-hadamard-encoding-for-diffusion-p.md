---
title: "LITHE: Lattice-Indexed Twin Hadamard Encoding for Diffusion Personalization"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.36193"
authors: ["Jian Jiang, Oya Celiktutan, Yaohui Wang, Yutong Ban"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.36193v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

Diffusion personalization services maintain growing catalogues of LoRA adapters, but GPU memory limits how many can stay resident (about 150 rank-16 adapters on an A100 80 GB GPU running FLUX.1-dev). We introduce LITHE, a LoRA-compatible deployment representation that stores each adapter as an integer-index stream over a deterministic Hadamard codebook. Bit packing lets us keep 10,000 adapter slots in under 80 GB. A warm decode takes 4.56 ms per adapter. The same on-disk indices support two serving modes. In index-resident mode, each image in a batch can use a different adapter. The decoded compiled mode runs within 1% of an optimized LoRA+compile baseline at $1024^2$ and 1.07-1.42x faster at lower resolutions. On disk, each rank-16 adapter averages 3.23 MB. Dense bf16 LoRA files are 47x and 190x as large at r=16 and r=64, respectively.
