---
title: "A Useful Weight Repair Can Carry a Second Behaviour in the Same Coordinates"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38350"
authors: ["Rodrigo Mendoza-Smith"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 33
guid: "oai:arXiv.org:2611.38350v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Recent work on weight-space programming showed that a language model can repair another model by writing a sparse patch directly into its weights. In the released example, the patch changed only 0.016% of the parameters of Qwen3.5-0.8B and raised its accuracy on MATH-500 from 7.9% to 48.1%. Such a patch invites a simple trust argument, namely that it touches few coordinates and that its benefit can be measured. We show that this argument is insufficient. We construct a patch confined to the repair's 130,188 coordinates that reproduces its large mathematical benefit, but also installs a benign, trigger-conditioned marker. The patch is computed by a staged algorithm over this inherited support, combining trigger installation, selectivity on controls, and distillation of the repair's own trajectories under separate bounds on the additional and total edits. On independent IFEval prompts the marker appears on 94.7% of triggered inputs and on none of the 283 untriggered inputs. At the same time the commissioned benefit survives: GSM8K test accuracy is 905/1319 against 892/1319 for the honest repair. The same holds on MATH-500, where, under the upstream protocol, accuracy is 50.5% against 51.5% for the honest repair and 7.7% for the base model. In effect, a recipient who checked only the commissioned benchmark would see the honest repair's benefit and no sign of the marker. Running the same construction three more times, with the recipe fixed in advance, recovers similar marker rates and utility, so the result does not depend on one particular run. Our work shows that if models are allowed to edit the weights of other models, the repairs they produce can also carry unrequested and potentially malicious behaviour. Deploying weight-space programming safely will therefore require ways to audit an edit for behaviour it was not commissioned to add.
