---
title: "ijson-pyodide 3.6.0.post1"
category: "Other"
source: "Simon Willison"
url: "https://simonwillison.net/2026/Dec/18/ijson-pyodide/"
authors: []
date: "2026-12-18T17:30:39+00:00"
score: 4
guid: "https://simonwillison.net/2026/Dec/18/ijson-pyodide/"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Release: ijson-pyodide 3.6.0.post1 See alse re2-pyodide the other day - the ijson Python streaming JSON parser library doesn't yet have a WebAssembly/Pyodide wheel on PyPI, so I've published this one as a stop-gap until they have their own. You can use it in pyproject.toml like this: dependencies = [ "ijson; sys_platform != 'emscripten'", "ijson-pyodide; sys_platform == 'emscripten'", ] Now that Datasette plugins work in Datasette Lite I keep finding dependencies like this that need a Pyodide wheel. Tags: pyodide , webassembly , python , projects , json , datasette-lite
