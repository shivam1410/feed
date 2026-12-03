---
title: "Optimistic Predicate Logic: Rethinking Multi-Objective Bayesian Optimization"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.02926"
authors: ["Quoc Phong Nguyen, Sunil Gupta, Bryan Kian Hsiang Low, Patrick Jaillet, Svetha Venkatesh"]
date: "Thu, 03 Dec 2026 00:00:00 -0500"
score: 10
guid: "oai:arXiv.org:2612.02926v1"
image: ""
generated: "2026-12-03T19:04:10+05:30"
---

We study multi-objective Bayesian optimization (MOBO) on finite domains with independent evaluation resources, so different objectives can be evaluated concurrently at different inputs. We introduce optimistic predicate logic (OPL) to express the correctness of a candidate Pareto set through pairwise objective comparisons. The verification yield (VY) tree propagates comparison scores to a root score and identifies a comparison to query. An availability mask restricts queries to objectives still available in the current batch. The confidence-bound variant, OPL-CB, certifies exact set recovery at a zero root score on the confidence event under a no-ties condition. The expected-improvement variant, OPL-EI, bounds the posterior probability of violating an individual comparison by at least a specified tolerance. For fixed Gaussian-process models under the no-ties condition, we use the first query of each nonempty batch to bound the cumulative OPL-CB root score. Its best-iterate value vanishes under an information-gain growth condition. We also derive a two-sided additive error for dominated selections and inadequate coverage. Across five benchmarks, the ranking of OPL-CB and OPL-EI by the reported coverage-based error varies across tasks.
