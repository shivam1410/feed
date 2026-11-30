---
title: "KVAE-3.0: Extending Tokenizers Capabilities with Latent Alignment"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2611.36545"
authors: ["Ivan Kirillov", "Denis Parkhomenko", "Andrey Shutkin", "Kirill Chernyshev", "David Chikovani", "Kirill Malakhov", "Azat Saginbaev", "Alexander Ivanov", "Ivan Mikheev", "Egor Silvestrov", "Valeria Kobenko", "Ilya Vasiliev", "Ilya Trushkin", "Vladimir Chernyy", "Konstantin Zakharov"]
date: "2026-11-25T19:00:00.000Z"
score: 25
guid: "2611.36545"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2611.36545.png"
generated: "2026-11-30T19:04:20+05:30"
---

State-of-the-art results in multimodal generation are achieved by Latent Diffusion Models (LDM), which rely on continuous representations of source media. Such representations should carry features of original data distribution, be compact enough for later computations and overall denoising predisposition (e.g. in flow matching approach). This report presents KVAE-3.0, set of tokenizers for audio/image/video domains with latent spaces possessing such properties, what is shown in series of experiments. Specifically, KVAE-Audio-Stereo is a 48 kHz VAE for general stereo audio at a 50 Hz latent rate, exceeding 70\% win-rate on generations quality comparison against leading opensource VAEs: Stable Audio 3 and LTX-2.5. An image model KVAE-2D-3.0 matches latent size of FLUX.2-VAE, obtains higher PSNR and SSIM on reconstruction, but also provide faster FID-convergence and even outperform the latter in side-by-side evaluation. KVAE-3D-3.0 compress frames spatially by factor of 32 and temporally by 4 and outperforms MiniMax-H3 over human preference tests on generations by visual and semantic quailty. Inference code and link to model weights are publically available at https://github.com/kandinskylab/kvae
