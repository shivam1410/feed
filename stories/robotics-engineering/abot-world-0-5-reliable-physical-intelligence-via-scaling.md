---
title: "ABot-World-0.5: Reliable Physical Intelligence via Scaling"
category: "Robotics & Engineering"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.05986"
authors: ["Fan Jiang", "Zhaoxu Sun", "Mengchao Wang", "Ziyu Zhu", "Chiyu Wang", "Yunpeng Zhang", "Xue Zheng", "Wenlin Liu", "Yun Wang", "Junfeng Ni", "Mingju Gao", "Hongyu Pan", "Yilun Chen", "Zhongxu Sun", "Yandan Yang", "Fei Yu", "Zengye Ge", "Mingchao Sun", "Yu Liu", "Yongchang Zhang", "Zhicheng Liu", "Zhe Gao", "Tingbing Xu", "Jiacheng Sui", "Junnan Lai", "Nianfei Fan", "Shufeng Liu", "Yuan Liu", "Fei Lu", "Mu Xu", "Ning Guo"]
date: "2026-12-02T19:00:00.000Z"
score: 40
guid: "2612.05986"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.05986.png"
generated: "2026-12-04T19:04:14+05:30"
---

The next frontier for interactive world models is not visual realism, but worlds whose physical consequences can be relied upon - governed by an unbroken Chain of Causation (CoC) in which every action alters scene state and shapes what follows. We present ABot-World-0.5, pairing Iris-5B for action-conditioned video with Halo-30B for native audiovisual generation, to establish how physical intelligence scales with interaction data and model capacity. Scaling from 150K to 1.2M samples more than doubles physical reliability for both models, lifting previously near-failing dynamics such as gravity into consistent behavior. At 1.2M, data alone brings both models together on local contact, whereas multi-agent reactions and long-term memory plateau at 5B and are unlocked by Halo-30B, which also surpasses Iris-5B's 1.2M score with 37.5% less data. Sustaining this scaling requires a closed-loop stack across data, training, and live interaction: PhysTracer curates temporally annotated causal events, EventAlign binds local prompts to audiovisual latents across shared context, and physics-guided recursive self-improvement turns rollout failures into targeted training data. At inference, few-step causal distillation and FantasyDecoder stream Halo at 720p and 24 FPS with synchronized audio, while FantasyEvo refines offline prompt harnesses for single-pass live steering. Together, these advances chart a full-stack path toward Reliable Physical Intelligence in worlds where users can anticipate the effects of every action.
