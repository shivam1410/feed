---
title: "ShuffleSnap: strided windowed exact reassignment for point-to-grid layout"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.06808"
authors: ["Kyle McDonald"]
date: "Mon, 07 Dec 2026 00:00:00 -0500"
score: 10
guid: "oai:arXiv.org:2612.06808v1"
image: ""
generated: "2026-12-07T19:23:50+05:30"
---

Giving each point of a 2D embedding its own grid cell with the least total squared displacement is a linear assignment problem too large for dense solvers at $10^5$ points. ShuffleSnap, inspired by Shellsort, solves small exact assignment problems in windows whose cells lie a stride apart, and shrinks the stride to one. Against certified optima it comes within hundredths of a percent on clustered layouts, including real UMAP embeddings, in seconds. Its errors are loops of one-cell shifts that no window can see, which make uniform points, concave masks and surplus cells hard.
