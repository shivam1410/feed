---
title: "The Dynamics of Spectral Bias in Operator Learning"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.34988"
authors: ["Conrad Ainslie, Ching-Yao Lai, Ashesh Chattopadhyay"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2611.34988v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

Spectral bias is the phenomenon where neural networks learn the low-wavenumber content of a target before its high-wavenumber content. We analyze the training dynamics of neural operators on the discrete Poisson problem and find that the bias is a property of the eigenbasis of the kernel that governs the training update, not of the wavenumber basis in which it is usually reported. A model that does not learn the operator retains its error in the eigendirections of this kernel with small eigenvalues, the rates at which training contracts the error. Under smooth forcing, which places little variance at high wavenumbers, every model, linear or nonlinear, has small eigenvalues along eigenvectors with high-wavenumber content. Under white forcing the linear models learn the operator, while the nonlinear models retain error in slow directions that depend on the coupling between training samples in the kernel and, for the GELU dense network, vanish when that coupling is removed. A representation that omits a set of modes has a zero eigenvalue for each of them. How the retained error appears in wavenumber then depends on how these eigendirections project onto the sine modes. When they are the sine modes, as for a spectral operator or a linear Fourier neural operator under smooth forcing, each wavenumber has its own rate and the error concentrates at high wavenumbers. When they are delocalized, as for dense networks under both forcings, the error has the same magnitude at every wavenumber. The spectrum of the true solution falls with wavenumber, so the relative error grows once the true solution drops below the error, and spectral bias appears without any mode being learned more slowly than another. The eigenvalues decide how much error remains and the eigenvectors decide where it appears in wavenumber. The high-wavenumber bias usually reported is this retained error seen in the sine basis.
