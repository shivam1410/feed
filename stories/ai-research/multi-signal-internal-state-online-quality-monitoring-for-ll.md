---
title: "Multi-Signal Internal-State Online Quality Monitoring for LLM Serving"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.03021"
authors: ["Yibo Zhao, Nengneng Yu, Sixian Xiong, Yunze Zhao, Zaoxing Liu"]
date: "Thu, 03 Dec 2026 00:00:00 -0500"
score: 45
guid: "oai:arXiv.org:2612.03021v1"
image: ""
generated: "2026-12-03T19:04:10+05:30"
---

Internal-state probes can flag hallucinations, unsafe outputs, and prompt injections while an LLM is still generating, at a fraction of the cost of text judges. Production deployments need many such probes at once, chosen per request and reading different layers and tokens. Yet serving engines replay CUDA graphs over continuously batched requests, leaving no clean way to reach activations: host hooks give up graph replay, in-graph probe kernels slow every decoding step, and data-collection layers copy fixed layers whether or not any monitor needs them. We present MISO (\emph{Multi-Signal Internal-State Online} monitoring), a system for LLM serving built on one idea: integrate monitoring per \emph{observation}, one request's activation at one layer and step, rather than per probe. Because probe demand is sparse and overlapping, MISO compiles all active monitors into a per-step capture plan, captures each planned observation once inside an unchanged CUDA graph, and shares it across monitors outside the graph. On vLLM, MISO adds at most 0.4\% median TPOT by default and 1.4--3.8\% under 16-monitor stress, versus 8.6--13.4\% for in-graph kernels that support only 9 of the 16 monitors. It exports $67\times$ fewer bytes than static capture and powers a multi-agent guard that cuts hijacking propagation in AutoGen from 52\% to 8\%.
