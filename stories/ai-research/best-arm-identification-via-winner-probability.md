---
title: "Best Arm Identification via Winner Probability"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25988"
authors: ["Le Yang, Yao Zhang"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 40
guid: "oai:arXiv.org:2612.25988v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

We study fixed-confidence best-arm identification (BAI) in multi-armed bandits, where the best arm is the one most likely to yield the largest reward in a comparison with one draw per arm. Changing the distribution of an arm that rarely wins can reverse the ranking of the leading arms. We derive a lower bound on the expected sample size for this task and use the associated information rate to design Track-and-Stop-P for reward distributions in regular exponential families with compact parameter sets. The algorithm allocates samples using a local Fisher approximation and stops using a certified lower bound on the full Kullback--Leibler projection. Under regularity conditions, it stops almost surely and identifies the best arm with probability at least $1-\delta$. As $\delta$ tends to zero, its almost-sure sample-size upper bound has leading term $\log(1/\delta)$ divided by the exact information rate attained by the local Fisher allocation. For Gaussian arms, suppose the two leaders have different variances and their winner-probability gap $\Delta$ tends to zero, while the other arms remain separated from first place. At fixed confidence, every valid procedure needs at least on the order of $\Delta^{-2}$ observations in expectation from each arm, even those far from first place. In this regime, the Fisher allocation has a closed form, and the ratio of its information rate to the optimal rate tends to one. In our experiments, two sampling rules based on classical BAI methods sample nonleading arms infrequently and tend to underestimate the gap in winning chances between the leaders. Track-and-Stop-P gives these arms a larger share of samples than either rule and stops earlier on average than uniform sampling.
