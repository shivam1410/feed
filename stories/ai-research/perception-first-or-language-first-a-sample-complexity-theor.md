---
title: "Perception First or Language First? A Sample-Complexity Theory of Visually Grounded Language Learning"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25935"
authors: ["Xin Zhang, Victor S. Sheng"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 60
guid: "oai:arXiv.org:2612.25935v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Abstract tasks that humans learn after starting school are often handled well by large multimodal models, yet these models frequently misunderstand things children grasp before age two, such as the fact that obscured objects do not disappear. This is a modern version of Moravec's paradox. Interestingly, the learning paths of humans and many such models are also exactly opposite. Children first learn to see from images alone and then spend the preschool years on grounding by matching heard words with seen objects. Many large models, on the other hand, connect language models that have read vast amounts of text to vision encoders that learn to see through image-text pairs. So, is learning to see through grounding sufficient to generate this paradox? We answer this with a simplified model where scenes are composed of nested components, captions name only one level of components, and text describes how these components are combined. Learners who first learn to see from images alone need only a few image-text pairs to learn each word. Learners who learn to see through grounding require a number of image-text pairs that increases exponentially with the number of levels between pixels and words, a number that cannot be reduced by reading more text. For abstract concepts, text actually saves exactly this exponential factor compared to pixels. Experiments on synthetic data matched the predictions. On real images, the number of image-text pairs required to name an object varied about tenfold depending on the pretrained vision encoder, with the fewest always required by learners who had never read text before.
