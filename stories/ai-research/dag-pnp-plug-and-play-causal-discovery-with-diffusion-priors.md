---
title: "DAG-PnP: Plug-and-Play Causal Discovery with Diffusion Priors"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00302"
authors: ["Nicolas Zilberstein, Ali Azizpour, Gonzalo Mateos, Santiago Segarra"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2612.00302v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

Causal discovery from observational data is challenging: outside specific identifiable regimes the joint distribution does not uniquely determine a directed acyclic graph (DAG), and even when uniqueness holds the combinatorial search over DAGs is notoriously hard at finite sample sizes. These difficulties motivate structural priors beyond data fit. Continuous optimization methods such as NOTEARS and DAGMA enforce acyclicity via differentiable penalties but do not incorporate learned priors over graph structure. We propose DAG-PnP, a plug-and-play algorithm that combines gradient steps on a linear structural equation model (SEM) data-fidelity objective with a DAGMA acyclicity penalty. It then applies denoising steps from a diffusion model trained on weighted DAGs. A barrier-aware step-size rule handles the singular geometry near the DAGMA feasible boundary. We establish a local fixed-point convergence result for the deterministic iteration under denoiser regularity assumptions. On synthetic SEMs and real-world cell signaling data, DAG-PnP recovers more plausible DAG structures than DAGMA or NOTEARS alone.
