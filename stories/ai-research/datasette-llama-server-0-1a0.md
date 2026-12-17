---
title: "datasette-llama-server 0.1a0"
category: "AI Research"
source: "Simon Willison"
url: "https://simonwillison.net/2026/Dec/9/datasette-llama-server/"
authors: []
date: "2026-12-09T22:49:53+00:00"
score: 30
guid: "https://simonwillison.net/2026/Dec/9/datasette-llama-server/"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Release: datasette-llama-server 0.1a0 The llama-server binary from the llama.cpp project is a gem - it can serve any GGUF model from Hugging Face with an OpenAI-compatible API (both chat completion and responses variations) and a neat JavaScript UI as well. The server also provides HTTP API endpoints for loading new models and checking on the server status... which enabled this new Datasette plugin. Install datasette-llama-server and Datasette gains a new page for managing a llama-server subprocess, including selecting which models are loading and even installing new ones from Hugging Face: There's a full demo of the plugin in the latest Datasette Advent calendar video . Tags: datasette-agent , llama-cpp , llm , datasette , hugging-face
