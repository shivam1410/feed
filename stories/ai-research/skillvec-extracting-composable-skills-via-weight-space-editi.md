---
title: "SkillVec: Extracting Composable Skills via Weight-Space Editing"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.02295"
authors: ["Rituraj Sharma", "Noah Provenzano", "Tu Vu"]
date: "2026-11-29T19:00:00.000Z"
score: 65
guid: "2612.02295"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.02295.png"
generated: "2026-12-06T19:58:33+05:30"
---

General-purpose LLM agents are increasingly expected to perform complex tasks that necessitate combining multiple specialized capabilities, which may be learned independently. While parameter-efficient adaptation methods such as LoRA offer a practical way to internalize individual skills as lightweight parameter updates, these adapters are not necessarily composable---directly combining them often suffers from negative interference. We introduce SkillVec, a method for extracting skill representations from independently trained LoRA adapters that naturally support composition. Our approach exploits the asymmetric structure of LoRA weight updates to remove sensitivity to common input directions and, when multiple training runs are available, preserve output directions that are consistently learned across these runs. Each skill vector is extracted independently and can be combined with others through simple addition without further training or coordination. We evaluate the effectiveness of SkillVec by composing a set of six diverse skills across six open-weight language models. SkillVec attains an average score of 70.5%, outperforming the strongest evaluated model merging baseline by 9.2 points while retaining approximately 96% of the base models' original performance on general knowledge and reasoning benchmarks. Furthermore, we demonstrate that independently trained telecom-support and multilingual skills can cooperate within a joint task (i.e., operating telecom tools and communicating in a specific language), achieving higher joint success than both merging baselines and joint multitask training across the base models we evaluate on.
