---
title: "Video-CER: Annotation-Free Grounded Video Understanding via Counterfactual Evidence Rewards"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.16076"
authors: ["Yeyao Tao", "Liaoyaqi Wang", "Elias Stengel-Eskin", "Hong Xu"]
date: "2026-12-09T19:00:00.000Z"
score: 25
guid: "2612.16076"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.16076.png"
generated: "2026-12-23T19:04:38+05:30"
---

Video question answering models often answer correctly without revealing where in the video the answer is supported, making predictions hard to verify. Temporal grounding tries to address this, but training it typically relies on temporal annotations that are expensive, noisy, and hard to scale. We propose Video-CER (Video understanding with Counterfactual Evidence Rewards), a reinforcement learning framework that learns grounding from question-answer labels alone. During Group Relative Policy Optimization (GRPO) training, the policy cites temporal segments alongside its answer, and a frozen evidence scorer evaluates them with two counterfactual rewards. The sufficiency reward favors segments that alone support the answer, and the necessity reward favors segments whose removal weakens support for the answer. Across grounded VideoQA, temporal grounding, and general VideoQA benchmarks, Video-CER improves localization without any temporal supervision: over the base model, grounded answer accuracy improves by 7.6 points on NExT-GQA and 7.2 points on ReXTime.
