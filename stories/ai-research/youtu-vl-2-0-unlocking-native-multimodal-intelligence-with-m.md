---
title: "Youtu-VL 2.0: Unlocking Native Multimodal Intelligence with Modality-Aware Capacity, Routing, and Memory"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2611.40926"
authors: ["Qinglong Zhang", "Yun Liu", "Yunjia Xi", "Junru Lu", "Lingfeng Qiao", "Xinyi Dai", "Qianwen Zhang", "Haoyu Cao", "Di Yin", "Qiang Lin", "Xing Sun", "Yinghui Li", "Jiarui Qin", "Yinsong Liu", "Deqiang Jiang", "Yunhang Shen", "Ke Li", "Xin Li", "Yongheng Zhang", "Biao Liu", "Daixian Liu", "Ao Shen", "Xianjie Liu", "Qian Cao", "Xueyan Wu", "Guotao Liang", "Yucheng Zhou", "Hang Zheng", "Renting Rui", "Qingyao Li", "Yanshu Li", "Zhuoshi Pan", "Yingqi Shi", "Jiayi Kuang", "Tianxiang Jiang", "Yilin Long"]
date: "2026-11-29T19:00:00.000Z"
score: 40
guid: "2611.40926"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2611.40926.png"
generated: "2026-12-01T19:03:48+05:30"
---

We introduce Youtu-VL 2.0, a native multimodal Mixture-of-Experts architecture, and pre-train Youtu-VL2.0-32B-A4B-Base on this design. Visual features from a Qwen3-VL vision transformer enter a shared autoregressive decoder that interleaves KDA and gated DSA layers at a 3:1 ratio. The backbone pairs fixed-size recurrent states with sparsely attended, latent-compressed key-value caches, and four-stream Gated Residual connections regulate information flow across depth. To balance cross-modal fusion with modality-specific specialization, a single token-level modality label coordinates three mechanisms. Specifically, MMoE partitions always-active shared experts by modality while preserving a common routed pool, modality-aware Quantile Balancing regulates routed capacity using independent text and vision bias states without auxiliary losses, and text-selective Engram provides lexical N-gram memory while zeroing lookup residuals at visual positions. We train the model on 15.2T tokens using a multi-stage curriculum that enforces exact per-step vision-language sample quotas per data-parallel rank, scaling to a 256K context window with square-root sample-length reweighting and a warm-up transition to sparse DSA. A co-designed training stack fuses routing, shared-expert packing, and node-local memory lookups, complemented by continuous telemetry and event-triggered loss-spike attribution. Across standard text protocols, continuation-based multimodal benchmarks, and 256K long-context evaluations, Youtu-VL2.0-32B-A4B-Base achieves strong performance.
