---
title: "Interpretable Compound Flood Forecasting with Evidence-Graded Explanations"
category: "Climate & Energy"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.35471"
authors: ["Xu Zheng, Zhuomin Chen, Al Lim, Wei Cheng, Jayantha Obeysekera, Mo Sha, Orlando Woods, Jason Liu, Dongsheng Luo"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 40
guid: "oai:arXiv.org:2611.35471v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

Learning-based compound flood models achieve high predictive accuracy, yet neither accuracy nor model-faithful explanations guarantee physical validity. Validating explanations against field observations is also difficult because extreme floods cannot be reproduced under controlled interventions. We introduce \emph{evidence grading}, a framework that assesses forecast explanations through model checks, observational diagnostics, and paired simulator runs sharing identical histories alongside untrained model controls, recording an explicit evidence class for each explanation type. We apply this framework to an interpretable forecasting system that predicts water levels from explicit future drivers across four architectures. Through one scenario interface, the system explains each forecast peak via three queries: driver attribution, scenario change, and minimum crossing rainfall (the least added rainfall needed to reach a high-water threshold). Across six flood regions on two continents, explicit scenario inputs largely preserve forecast skill. On a simulated coastal network, evidence grading shows that all four architectures learn the node ranking of rainfall impacts and recover 70\% to 97\% of the simulated rainfall response, a property accuracy alone cannot verify, while missing the inland propagation of coastal surge and control operations. Where observational checks cannot resolve driver responses in real systems, grading classifies explanations as \emph{not checkable}. Graded evidence thus systematically separates partially supported, contradicted, and uncheckable explanations for each architecture.
