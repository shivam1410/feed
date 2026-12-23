---
title: "Beyond Semantic Relevance: Constraint-Aware Reranking for Industrial Product Matching"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.36186"
authors: ["Jiayi He, Yuanfang Ren, Zhenhao Li, Chenguang Li, Yuchen Wang"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.36186v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

Industrial procurement often hinges on a single character in a model code. A semantic ranker may overlook that character, while an extraction error can lead a rule to reject a suitable product. We study how to reduce specification conflicts while retaining eligible offers in business-to-business product search. Our deployed system pairs a MacBERT ranker with a rule engine built on Google's Common Expression Language. In the reward-based refinement of MacBERT, only 129 of 13,351 groups yielded different rewards across sampled orderings. We examine the complementary evidence supplied by typed attribute comparisons. We weight each conflict by its estimated probability of confirmation and derive a decision margin that accounts for shared uncertainty across candidates. In a paired replay, two extraction configurations agreed on only eight of 35 distinct reversals in rule decisions. Among 1,180 lists with a unique semantic leader, a hypothetical score penalty of 0.01 on that leader changed the winner in 39.3% of cases. These findings motivate a ranking policy that weighs the reliability of a conflict against the score gap between competing offers.
