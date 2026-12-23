---
title: "What Does a Fitted Temperature Measure?"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.36237"
authors: ["Noriaki Abe, Gendo Kumoi"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.36237v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

Temperature scaling calibrates a classifier with a single scalar $T$ that minimizes the negative log-likelihood on a validation set. Under an additive Gaussian noise model in logit space, $T$ is often read as the noise level. We show that this interpretation fails, and we characterize what the fitted temperature $T_{\mathrm{eff}}$, the reciprocal of the Platt scaling slope, measures. First, when the true logit has a finite variance, $T_{\mathrm{eff}}$ measures the product of smoothing by the noise and shrinkage toward the prior. Second, if the classifier logit has the same scale as the true logit, the observable logit variance separates the two factors, and the logit-error variance can be estimated without knowing the true logit. Third, once a scale mismatch is allowed, the logit-error variance is not point identified. Under Gaussianity and the probit approximation, the identified set, given in closed form, implies only an upper bound $\alpha\le T_{\mathrm{eff}}$ on the scale coefficient $\alpha$ of the classifier logit and a lower bound on the logit-error variance; $\alpha=1$ can be refuted but not confirmed. The routes to point identification either require unrealistically large samples or break down under assumption violations of the size observed in our semi-synthetic setting. In a semi-synthetic setting where the true logit is known (CIFAR-10/100, 52,200 column-epoch observations), the upper bound holds in 99.9% of the observations, and the estimator underestimates the logit-error variance in every observation with $\alpha\le0.95$. Our contribution is the interpretation of the fitted temperature, not calibration performance.
