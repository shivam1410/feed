---
title: "datasette-unsafe-root-for-all 0.1a0"
category: "Cyber Security"
source: "Simon Willison"
url: "https://simonwillison.net/2026/Dec/18/datasette-unsafe-root-for-all/"
authors: []
date: "2026-12-18T15:33:37+00:00"
score: 12
guid: "https://simonwillison.net/2026/Dec/18/datasette-unsafe-root-for-all/"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Release: datasette-unsafe-root-for-all 0.1a0 A really simple Datasette plugin - here's the full implementation: from datasette import hookimpl @ hookimpl def actor_from_request (): return { "id" : "root" } I found myself wanting this for my local development servers - running this to get a root session for all requests is useful for testing new plugins: uvx --with datasette-unsafe-root-for-all datasette --root Tags: datasette , uv
