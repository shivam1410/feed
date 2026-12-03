---
title: "Local Affine Quantization for KV Caches: From Shared Ranges to Prediction Error"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.03029"
authors: ["Shrey Shah, Rohith Kukkala"]
date: "Thu, 03 Dec 2026 00:00:00 -0500"
score: 40
guid: "oai:arXiv.org:2612.03029v1"
image: ""
generated: "2026-12-03T19:04:10+05:30"
---

Local four-bit KV-cache quantization preserves language-model quality on some models and fails severely on others. Across eight models, we find small value penalties but widely varying key sensitivity. We investigate a source of this variation: persistent channel offsets that consume a shared key range. A fixed offset cancels in exact softmax attention, yet rounding can turn it into position-varying error that changes relative logits. Native-key measurements show that rare rounding-code changes account for substantial temporal-error energy. In two biased architectures, the rotated key-projection bias accounts for nearly all measured first-layer key energy. Subtracting it before quantization and restoring it afterward repairs severe four-bit degradation; StableLM also benefits from tracking its positional trajectory rather than removing only its fixed mean. To locate the prediction effects, we fit complete baseline and centred grids before substituting reconstructed outputs on shifted coordinates or their block neighbours. Shifted-coordinate outputs suffice for almost all four-bit recovery in Qwen2.5. At two bits, neighbouring outputs become consequential, with the attribution depending on the selected coordinates. Local reconstruction error and attention divergence can improve while prediction loss worsens. Whole-model comparisons establish a practical limit: centring repairs a retained channel-grouped layout, while token grouping gives lower loss at two-bit keys across the tested panel. The study connects shared ranges to prediction error and separates fixed-offset removal from reconstruction of a positional component.
