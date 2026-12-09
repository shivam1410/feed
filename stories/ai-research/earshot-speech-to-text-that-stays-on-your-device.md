---
title: "Earshot: speech to text that stays on your device"
category: "AI Research"
source: "Simon Willison"
url: "https://simonwillison.net/2026/Dec/8/earshot/"
authors: []
date: "2026-12-08T22:38:00+00:00"
score: 30
guid: "https://simonwillison.net/2026/Dec/8/earshot/"
image: ""
generated: "2026-12-10T02:02:35+05:30"
---

Speech to text can now run inside a web page on your phone. Robert Wittams ported Cohere's Transcribe 2 Nano model to ONNX and shrank the numbers it stores to 4 bits. That cut the size from 933MB to about 290MB. The result ran real time transcription in Mobile Safari on an iPhone, through a Hugging Face demo. It matters because your audio can be transcribed on your own device instead of on someone else's server.
