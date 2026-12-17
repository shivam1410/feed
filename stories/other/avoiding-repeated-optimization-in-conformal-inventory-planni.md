---
title: "Avoiding Repeated Optimization in Conformal Inventory Planning"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25839"
authors: ["Jize Li, Yihua Xu, Jiani He, Yan Lyu, You Lin, Shangjing Tang, Yidan Hu, Rubing Qiang"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 10
guid: "oai:arXiv.org:2612.25839v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Selecting an asymmetric conformal interval for inventory planning can be computationally redundant: a finite calibration pool maps many nominal tail allocations to the same residual ranks, interval paths, and ultimately controller inputs. We formalize when that redundancy can be reused without changing the original finite-grid selection. Endpoint groups candidates after their interval paths are constructed, whereas Rank-first groups complete residual-rank paths before constructing representative endpoints. Neither method treats matching intervals alone as sufficient; a rollout is shared only after the complete controller inputs agree, which preserves decisions and costs under deterministic control. We further certify generalized interval score (GIS) selection with label-specific weights, numerical exclusion bounds, and bitwise equality checks, thereby retaining the minimum, every minimizing label, and the prescribed tie-breaking winner under the stated conditions. In M5 replays, Endpoint reduces controller calls from 390 and 774 to 42, with process speedups of 2.55x and 3.28x; Rank-first is slower because path grouping adds overhead. Certified scoring is faster on the three larger M5 grids, whereas equality reuse is most useful in synthetic zero-penalty full ties. Shared-capacity experiments also show the limit of reuse: distinct supported intervals can produce different allocations. These are computational equivalence results, not new coverage guarantees, and the operational evidence remains simulation-based.
