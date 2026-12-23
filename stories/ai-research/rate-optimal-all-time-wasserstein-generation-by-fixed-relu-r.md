---
title: "Rate-Optimal All-Time Wasserstein Generation by Fixed ReLU Recurrences"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.36284"
authors: ["Lei Huang, Lingyou Pang, Tianyu Wang, Jianyu Lin"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2612.36284v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

We determine the worst-case Wasserstein error for a generator that repeatedly applies one fixed ReLU layer to a state initialized from a scalar uniform input. For any Borel law on $[0,1]^k$, a single real bias programs a rational layer of width $4k+29$ to attain $W_p$ error $O_{k,p}((1+t)^{-1/k})$ at every integer time $t\geq 0$ for all finite $p\geq 1$. A matching lower bound holds for the generated laws even if a fixed-width competitor chooses all parameters and a common stopping time anew for each target and budget. At a prescribed order $p$, the optimal worst-case growth exponent of the input Lipschitz constant is $\max\{p,k-1\}/k$. For one program serving all finite orders, a prescribed eventual bound is attainable precisely when it outgrows every polynomial. Through $T$ updates, the construction uses $O_k(T+1)$ bits per register and $O_k(\log^2(2+T))$ fair bits.
