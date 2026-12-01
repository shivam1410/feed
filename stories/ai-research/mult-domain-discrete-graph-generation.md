---
title: "Mult-Domain Discrete Graph Generation"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38253"
authors: ["Jay Revolinsky, Harry Shomer, Haoyu Han, Jiliang Tang"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 22
guid: "oai:arXiv.org:2611.38253v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Current graph generative models are overwhelmingly trained on a single input distribution and then sampled to reproduce it. In this work, we propose extending graph generation into multiple structural domains. Under our proposed multi-domain setting, existing single-domain models, even when given a domain label, sample every domain from a single shared internal distribution. In preliminary benchmarking, we demonstrate the existing model paradigm fails, even when state-of-the-art models are trained with multi-domain awareness. To address this, we propose Discrete-interpolative Graph Generation or DiG$^{2}$, a graph flow-matching model specially-designed to internalize domain-conditioning along a bridged discrete path. Benchmarking demonstrates that DiG$^{2}$ achieves at least $85\%$ sampling accuracy across all tested domains, while current domain-conditioned models suffer mode-collapse. Additionally, of the domain-conditioned generators we test, only DiG$^{2}$'s embedding blend moves molecular properties monotonically from QM9 to ZINC at fixed size and extends past the ZINC row. This interpolation mechanism uncovers targeted molecule generation for achieving comparable performance relative to model $38$ times larger. Source Code: https://github.com/revolins/DiG2
