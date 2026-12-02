---
title: "Decoupling Temporal Memory from Representational Width in Vector-Symbolic Computing via Legendre Memory"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00269"
authors: ["Ryozo Masukawa, Hyunwoo Oh, Sanggeon Yun, SungHeon Jeong, Haleh Alimohamadi, Mohsen Imani"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2612.00269v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

Reservoir computing fixes a recurrent network and trains only its readout, and hyperdimensional computing (HDC) recasts that reservoir as a single wide vector updated by permutation. Both tie temporal depth to representational width: an echo state network's memory capacity is bounded by its reservoir size, and a cyclic shift on D registers wraps after D steps, so widening the vector is the only way to remember further back. We introduce LegHD, which replaces the permutation recurrence with the memory cell of a Legendre Memory Unit (LMU), so that the window theta and order d govern what is retained while D independently governs noise robustness. The reservoir is closed form and stores zero parameters against d^2 + d for a random echo state network, and the readout is a single-pass bundling with no ridge solve. At matched state width the Legendre basis beats the better random basis in 20/20 configurations (mean +0.144). Clean accuracy moves +0.082 along d but only +0.015 along D, while stored-weight bit flips amplify the dependence on D by 2.45x. Across four real streams LegHD leads by +0.161 to +0.385 (mean +0.266) at one untuned setting. Because the similarity averages the d per-degree kernels, a flip in one state coefficient moves it by 1/d and a flip in a prototype moves it by 1/D, so we allocate precision by Legendre degree: at two bits per coefficient this recovers 0.433 against 0.266 for uniform allocation.
