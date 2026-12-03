---
title: "When Does Constraint Enforcement Preserve Expressivity?"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.03017"
authors: ["Juho Bae, Navid Azizan"]
date: "Thu, 03 Dec 2026 00:00:00 -0500"
score: 12
guid: "oai:arXiv.org:2612.03017v1"
image: ""
generated: "2026-12-03T19:04:10+05:30"
---

Many approaches to constraining neural network outputs rely on a modular design in which a raw neural network backbone provides approximation power and a correction layer enforces constraints. Existing methods handle a wide range of constraints, from affine and quadratic to linear matrix inequalities and general nonlinear constraints. While some architectures implement the correction in closed form, others use iterative updates that progressively reduce constraint violations, particularly when a single-step correction is computationally difficult. We develop a unified theory of correction operators between function spaces to characterize when correction-based architectures preserve or lose backbone expressivity. We prove that corrected networks inherit universal approximation of feasible targets from the raw class under verifiable conditions on the correction operator or the geometry of the feasible set. For iterative corrections, we establish universal approximation guarantees at arbitrary iteration count and identify conditions under which approximation-error bounds for the raw class transfer to the corrected class with an iteration-independent factor. Consequently, one can choose a sufficient backbone approximation accuracy according to the desired overall approximation accuracy, independently of the iteration count. Applying the theory to a broad range of existing architectures yields previously unavailable universal approximation guarantees and recovers established ones. Furthermore, we establish a fundamental limitation of the modular design principle. This limitation applies to prescribed Lipschitz bounds, monotonicity, convexity, and certain ODE/PDE solution classes. Any correction that relies only on the raw function's local behavior and enforces feasibility on the entire space of continuous functions must map every raw function to the same feasible function.
