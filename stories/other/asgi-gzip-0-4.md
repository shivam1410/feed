---
title: "asgi-gzip 0.4"
category: "Other"
source: "Simon Willison"
url: "https://simonwillison.net/2026/Dec/22/asgi-gzip/"
authors: []
date: "2026-12-22T23:49:26+00:00"
score: 5
guid: "https://simonwillison.net/2026/Dec/22/asgi-gzip/"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Release: asgi-gzip 0.4 My asgi-gzip library imitates gzip compression support from Starlette using a scraping technique to alert me to changes in that library. This release catches up to Starlette's most recent implementation , including running compression tasks for large responses in a thread (except for in Pyodide, since that platform doesn't support additional threads). Tags: starlette , gzip , asgi , pyodide
