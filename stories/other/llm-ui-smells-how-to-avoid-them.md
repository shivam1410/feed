---
title: "LLM UI Smells & How to Avoid Them"
category: "Other"
source: "Simon Willison"
url: "https://simonwillison.net/2026/Dec/7/llm-ui-smells/"
authors: []
date: "2026-12-07T05:33:18+00:00"
score: 25
guid: "https://simonwillison.net/2026/Dec/7/llm-ui-smells/"
image: ""
generated: "2026-12-08T19:36:48+05:30"
---

LLM UI Smells & How to Avoid Them Everyone is familiar with the tells of LLM-generated text - "worth naming", "No X, no Y", "that's why X mattered", etc . The more you lean into tools like Claude to help with UI design the more you start to notice the tells that show up in that context as well. Taylor Finley collected a bunch of these in this handy Gist. There are plenty that I've encountered in my own experiments : Monospace "Eyebrows" & Tactical Furniture - those weird little ALL CAPS sub-headings that Claude loves to put at the top of a page or section. Context Leakage in Copy & Headers where the model can't resist adding "All files processed locally in your browser" to any tool that uses <input tye="file"> without uploading to a server. "Fingernail" Cards & Card Inception - Claude loves those cards with a colored curved border on the top! Performative Marketing Copy , which Taylor describes as "Every screen reads like an insecure startup landing page". The Gist is designed to be pasted into an agent to have it run an audit pass. I tried it on one of my own projects and it spotted something I hadn't yet stamped out. Via Hacker News Tags: ai , generative-ai , llms , claude
