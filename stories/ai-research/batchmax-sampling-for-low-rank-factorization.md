---
title: "BatchMax Sampling for Low-rank Factorization"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00508"
authors: ["Kevin S. Miller, Luke Stovall"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 10
guid: "oai:arXiv.org:2612.00508v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

Column subset selection approximates a matrix using the span of a small subset of its columns. We study BatchMax, which draws candidates with probabilities proportional to squared residual norms and selects the candidate giving the largest decrease in squared Frobenius error. This combines adaptive residual sampling (ARS) with greedy scoring of a small candidate batch. We derive the exact selection law and prove that the expected one-step gain dominates ARS at a common state. Deterministic lower bounds on averaged gain factors yield a sufficient iteration budget for controlling the expected approximation error. For mutually orthogonal tight frames, we give an explicit sufficient batch size for strictly smaller expected squared Frobenius error than ARS after the same number of selections at a level-boundary target rank. A two-step counterexample clarifies why local gain dominance alone does not imply smaller final error. Numerical experiments on kernel, image, audio, and synthetic matrices show that BatchMax approaches greedy accuracy on several datasets and even outperforms it on another. Separate runtime scaling experiments demonstrate modest overhead relative to ARS in the tested implementation.
