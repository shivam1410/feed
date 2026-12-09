---
title: "A web app for running live transcription through Cohere Transcribe 2"
category: "AI Research"
source: "Simon Willison"
url: "https://simonwillison.net/2026/Dec/7/transcribe-2/"
authors: []
date: "2026-12-07T21:46:56+00:00"
score: 30
guid: "https://simonwillison.net/2026/Dec/7/transcribe-2/"
image: ""
generated: "2026-12-10T02:02:35+05:30"
---

Simon Willison built a live transcription app for Cohere's new Transcribe 2 models. The models don't support live transcription directly, so Claude Opus 5.5 found a workaround. It spots short pauses, transcribes from the start up to each pause, then keeps re-running the growing clip up to 20 seconds. Words appear as you talk, though sometimes they get swapped, like 'ocean' becoming 'oceonography'. It matters because it brings live transcription to models that were not built for it.
