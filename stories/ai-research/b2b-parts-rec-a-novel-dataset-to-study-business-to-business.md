---
title: "B2B-Parts-Rec: A Novel Dataset to Study Business-to-Business Recommendation Problems"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.36801"
authors: ["Francesca Stefano", "Francesco Zanichelli", "Dietmar Jannach"]
date: "2026-12-21T19:00:00.000Z"
score: 25
guid: "2612.36801"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.36801.png"
generated: "2026-12-24T19:04:26+05:30"
---

Recommender systems (RS) research is dominated almost entirely by Business-to-Consumer (B2C) benchmarks, such as e-commerce and media streaming, partly because of the wide availability of public datasets in these domains. The Business-to-Business (B2B) domain remains comparatively unexplored, largely because inter-and intra-company transactional data are highly proprietary and no comparable public datasets exist. To support the development of RS tailored to the B2B setting, we introduce B2B-Parts-Rec, the first publicly available large-scale dataset of real-world B2B industrial procurement transactions, comprising 24,512 orders with 285,919 order lines collected over six years from a global network of industrial companies operating in the food and beverage manufacturing sector. After a rigorous anonymization process, we release an analysis pipeline that characterizes the domain's distinctive statistical properties, including a strong popularity skew, marked seasonality, and a pronounced dominance of repeat purchases over item discovery. Furthermore, we provide a reproducible evaluation framework for sequential recommendation models, including a repeat-aware baseline, considering two complementary evaluation protocols. To demonstrate that our dataset indeed contains features suitable for designing novel B2B recommendation models, we conduct experiments with a two-stage hybrid re-ranking approach, FASER (Feature-Augmented Sequential Ranking). FASER combines SASRec with LightGBM and serves as a proof of concept showing that explicitly encoding B2B-specific contextual features, such as machine compatibility and purchase recency, can lead to marked performance gains over existing sequential baselines. All code is publicly available at https://github.com/Infraste03/B2B-Parts-Rec, and the dataset is archived on Zenodo at https://zenodo.org/records/19492687.
