---
title: "datasette-llama-server-mac 1.1.1a0"
category: "AI Research"
source: "Simon Willison"
url: "https://simonwillison.net/2026/Dec/9/datasette-llama-server-mac/"
authors: []
date: "2026-12-09T22:58:54+00:00"
score: 25
guid: "https://simonwillison.net/2026/Dec/9/datasette-llama-server-mac/"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Release: datasette-llama-server-mac 1.1.1a0 A cheeky little plugin that bundles the latest complied macOS binary of llama-server from llama.cpp - I built this so I could include this uvx one-liner in my demo video and have it start a working Datasette + Datasette Agent + llama-server combination with a single command: uvx --with datasette-llama-server-mac \ --with datasette-apps --with datasette-agent \ datasette --root --internal internal.db Running that command on a Mac should bring up a Datasette server that runs the bundled llama-server binary and provides a UI for installing and running local models. Tags: llama-cpp , datasette , uv
