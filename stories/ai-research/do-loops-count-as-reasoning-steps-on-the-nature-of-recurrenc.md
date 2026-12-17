---
title: "Do Loops Count as Reasoning Steps? On the Nature of Recurrence in Pretrained Looped Language Models"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25599"
authors: ["Siqi Zhu, Zhanyang Jin, Suozhi Huang, Jiaxuan You"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 35
guid: "oai:arXiv.org:2612.25599v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Looped language models scale test-time computation by repeatedly applying a shared block of Transformer layers. What does each loop compute in a pretrained language model? We examine the next-token predictions and hidden states of open-weight models after each loop and intervene on the hidden states. We find that loops do not generally correspond one-to-one to reasoning steps. A later loop refines an existing prediction far more often than it changes it: in every model it keeps the top-ranked token and raises its probability for 42\% to 68\% of generated tokens and replaces it for 3\% to 22\%. Gains in reasoning accuracy saturate near the default loop count, and the most likely next token stabilizes whether the hidden state converges, drifts, or cycles. Late loops still build representations for later tokens, which non-looped models build in their early layers. In our experiments, extending a chain of thought (CoT) raises reasoning accuracy more than adding loops at matched compute. Recurrence remains effective when reasoning length is constrained, and it allows the model to generate fewer tokens without losing accuracy. As predictions stabilize early, speculative decoding from early loops reduces latency, and cross-loop KV sharing increases throughput under a memory limit.
