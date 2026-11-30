---
title: "DecisionReplay: A Corpus and Offline Simulator for Ensembling Decision Models"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2611.34627"
authors: ["Dean Ariel", "Seffi Cohen"]
date: "2026-11-24T19:00:00.000Z"
score: 45
guid: "2611.34627"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2611.34627.png"
generated: "2026-11-30T19:04:20+05:30"
---

Comparing ensembles, routers and cascades requires the output of every model on every item, and its cost. Stored collections built for routing keep no per-option probabilities. We provide a dataset on which ensemble methods, routers and cascades are simulated quickly, without new model calls. DecisionReplay holds the probability vectors of 17 commercial decision models, endpoints that return a probability for every answer option, on 35 benchmarks, with the token counts, billed cost and measured latency of every call, all released. A deterministic simulator replays any policy that selects, combines or cascades them. One well-chosen model per benchmark is hard to beat: pooling all models loses 2.7 accuracy points to it, and stacking gains 1.0 points at 3.4 times its cost. The models are wrong together: two that are both wrong choose the same wrong option in 72% of cases. The best router matches that model at 64% of its cost, and certified early exit cuts the cost of a stacked ensemble by 43% without changing an answer. DecisionReplay makes it cheap and fast to test whether a new method changes these results.
