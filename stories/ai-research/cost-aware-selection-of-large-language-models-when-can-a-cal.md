---
title: "Cost-aware selection of large language models: when can a calibration winner be trusted?"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25933"
authors: ["Joe Mansour"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 68
guid: "oai:arXiv.org:2612.25933v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Here's a way to pick an AI model without guessing. You set an exchange rate between accuracy and price, test every candidate on the same calibration questions, then freeze your choice before the real test. When one model was clearly better value, the method found it. On FinQA it picked the best candidate in all three runs, 5.5 to 7.6 points ahead of the best default. When models were nearly tied, it lost up to 2.4 points. Overall the gain was only 1.0 point. A calibration lead above 2 points was a good sign the pick would hold.
