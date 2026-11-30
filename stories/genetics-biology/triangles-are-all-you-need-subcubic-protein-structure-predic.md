---
title: "Triangles Are All You Need: Subcubic Protein Structure Prediction with TriHyena"
category: "Genetics & Biology"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.35055"
authors: ["Alireza Moradzadeh, Ben Fauber, Youhan Lee, Nathaniel Corley, Rohith Krishna, David Baker, Michelle Gill, Emine Kucukbenli, Saee Paliwal, Olivia Viessmann"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 62
guid: "oai:arXiv.org:2611.35055v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

Triangle attention (TriAttn) and triangle multiplication (TriMul) are core operations in protein structure models, but their cubic scaling limits training and inference on large biomolecules. We introduce TriHyena, a gated FFT-based triangle mixer with O(L^2 logL) compute complexity. At sequence length 2048, TriHyena trains 3.2 - 7.0x faster than TriAttn and 1.5 - 1.7x faster than TriMul across NVIDIA B300, B200, H200, H100, and A100 GPUs, with further gains at wider pair representations. In reduced-scale RoseTTAFold3 (RF3) ablations, replacing TriAttn with TriHyena preserves baseline protein and protein-protein interface lDDT. Replacing both TriAttn and TriMul with TriHyena, yielding an all-TriHyena model, retains baseline lDDT for monomers and is close in lDDT (-0.04) for protein interfaces. In protein generation with Genie2, replacing TriMul with TriHyena yields comparable designability and diversity. TriHyena is thus an efficient substitute for TriAttn and TriMul, and a basis for architectures that further reduce computational cost. Code: https://github.com/NVIDIA-BioNeMo/nvSubquadratic .
