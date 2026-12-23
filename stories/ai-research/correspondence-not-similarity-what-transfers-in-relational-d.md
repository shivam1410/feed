---
title: "Correspondence, Not Similarity: What Transfers in Relational Distillation"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.36258"
authors: ["Fariborz Taherkhani (Absentia Labs), Rohola Zandie (Absentia Labs), Farhan Khodaee (Absentia Labs)"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.36258v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

Relational distillation trains a student to reproduce a teacher's pairwise similarities. Gains are usually measured against supervision alone, conflating three ingredients: a relational penalty, a specific teacher-student correspondence, and a teacher worth distilling. We separate them with a fixed readout: frozen MiniMol similarities distilled into a supervised CheMeleon encoder, every arm scored identically by TabPFN. A conditional local risk decomposition ranks donor assignments only by teacher mismatch projected through supervised curvature; where that projection annihilates same-molecule mismatch, identity is optimal. Three controls test this on 58 benchmark tasks and nine ExpansionRx transfer endpoints, five paired repetitions. Against validation-selected ordinary adaptation, real correspondence improves 42-45/58 task means and cuts primary-scale transfer error by 1.2-1.3%. Cycle-matched random guidance improves 26/58, last of seven transfer arms: the gain needs the correspondence, not the penalty. No cohort or scale resolves structural reassignment ahead of same-molecule guidance, as predicted. Both guided arms close only 18-39% of the primary-cohort gap to the frozen teacher, the strongest arm. The question is whether the correspondence is real, not the molecule.
