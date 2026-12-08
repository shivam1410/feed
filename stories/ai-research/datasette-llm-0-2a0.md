---
title: "datasette-llm 0.2a0"
category: "AI Research"
source: "Simon Willison"
url: "https://simonwillison.net/2026/Dec/5/datasette-llm/"
authors: []
date: "2026-12-05T23:12:52+00:00"
score: 15
guid: "https://simonwillison.net/2026/Dec/5/datasette-llm/"
image: ""
generated: "2026-12-08T19:36:48+05:30"
---

Release: datasette-llm 0.2a0 Installing Datasette Agent always pulls in the datasette-llm dependency, which itself pulls in LLM . datasette-llm now adds a datasette llm sub-command to Datasette which makes all of the standard LLM commands available. This means that you can configure an API key like this: datasette llm keys set openai # Paste key here Previously you needed to use LLM directly, but if you had installed Datasette using Homebrew or uv tool install datasette followed by the plugin then LLM would not be on your $PATH . Tags: llm , datasette , generative-ai , datasette-agent , ai , llms
